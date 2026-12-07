# D3D12 Batched Raytracing Acceleration Structure Builds <!-- omit in toc -->

This document specifies a D3D12 command list method that records an array of raytracing acceleration structure builds in one call, so that implementations can execute independent builds together instead of inferring the batch themselves.

Version 0.1

---

## Contents <!-- omit in toc -->

- [Introduction](#introduction)
- [Problem Statement](#problem-statement)
- [Goals](#goals)
- [Non-Goals](#non-goals)
- [Overall Design](#overall-design)
  - [Design Questions](#design-questions)
- [API](#api)
  - [D3D12\_BUILD\_RAYTRACING\_ACCELERATION\_STRUCTURE\_BATCHED\_DESC](#d3d12_build_raytracing_acceleration_structure_batched_desc)
  - [D3D12\_BUILD\_RAYTRACING\_ACCELERATION\_STRUCTURES\_FLAGS](#d3d12_build_raytracing_acceleration_structures_flags)
  - [BuildRaytracingAccelerationStructures](#buildraytracingaccelerationstructures)
  - [Usage Example](#usage-example)
- [Semantics](#semantics)
  - [Equivalence to Single Builds](#equivalence-to-single-builds)
  - [Execution Order and Concurrency](#execution-order-and-concurrency)
  - [Batch Independence](#batch-independence)
  - [Postbuild Information](#postbuild-information)
  - [Empty Batches](#empty-batches)
  - [Results and Determinism](#results-and-determinism)
- [Interactions](#interactions)
- [Runtime Behavior](#runtime-behavior)
  - [Availability and Runtime Fallback](#availability-and-runtime-fallback)
  - [Runtime Validation](#runtime-validation)
  - [Debug Layer Validation](#debug-layer-validation)
  - [GPU-Based Validation](#gpu-based-validation)
- [DDI](#ddi)
  - [DDI Function](#ddi-function)
  - [Driver Requirements](#driver-requirements)
- [Implementation Notes](#implementation-notes)
- [Application Guidance](#application-guidance)
- [Test Plan](#test-plan)
  - [Conformance Tests](#conformance-tests)
  - [Runtime and Debug Layer Tests](#runtime-and-debug-layer-tests)
- [Future Work: Indirect Classic Builds](#future-work-indirect-classic-builds)
- [Open Issues](#open-issues)
- [Change Log](#change-log)

---

## Introduction

Applications build many acceleration structures at once. A frame typically refits or rebuilds tens to hundreds of bottom-level acceleration structures (BLASes) for skinned, deformed or newly streamed geometry, then builds top-level acceleration structures (TLASes) over them. The builds within each group are independent of each other.

Today D3D12 accepts one build per call: [BuildRaytracingAccelerationStructure](Raytracing.md#buildraytracingaccelerationstructure). Without a barrier between them, consecutive builds may already run in any order and overlap. But a driver sees them one at a time and can't know whether more will follow before the next barrier.

This feature adds `BuildRaytracingAccelerationStructures`, which takes an array of builds in one call. Each element is a build description together with its own postbuild information descriptions, so each element carries exactly the arguments of one `BuildRaytracingAccelerationStructure` call. The call has the semantics of those single calls recorded back to back with no barriers between them.

---

## Problem Statement

GPU acceleration structure builders are multi-pass. A typical builder produces leaves, computes Morton codes, sorts them, builds the hierarchy (LBVH, PLOC or H-PLOC), encodes the result and writes a header. Each pass depends on the previous one through an internal barrier. When builds arrive one per call:

- **The GPU drains between the passes of every build.** Each internal barrier waits for all outstanding work, including passes of other builds that could have overlapped. Small builds suffer most. Their passes are often a single workgroup or a few, so a driver that executes single builds serially leaves most of the GPU idle. Batching lets each pass run across all builds of the batch, with one barrier per pass. The barrier count is then set by the number of passes, not the number of builds.
- **Fixed CPU costs are paid per build:** argument conversion, validation, and saving and restoring internal state around each build.

To batch today, a driver has to infer the batch. It defers each build until a barrier or a dependent operation, then runs the deferred builds pass by pass. vkd3d-proton, which implements D3D12 on Vulkan, merges consecutive builds into one `vkCmdBuildAccelerationStructuresKHR` call this way. Implicit batching has costs:

- Each deferred build's CPU-side inputs must be copied, because geometry descriptions are only valid during the call.
- The driver must choose flush points, such as barriers, other acceleration structure operations, queries and `Close`. Work then executes away from where the application recorded it, which shifts timestamps and debug-marker ranges.
- The driver must track hazards. Content that omits a barrier between dependent builds works when builds are serialized, and breaks when they are deferred. vkd3d-proton flushes its batch when a build reuses a deferred build's scratch memory. It also never batches top-level and bottom-level builds together, because shipping content builds a TLAS over just-built BLASes without a barrier.
- The debug layer can't validate an independence contract that is only implicit.

Batched entry points already exist elsewhere, and applications and drivers already use them:

- **Vulkan** has had `vkCmdBuildAccelerationStructuresKHR(commandBuffer, infoCount, pInfos, ppBuildRangeInfos)` since `VK_KHR_acceleration_structure` (2020). The builds in one command must not alias each other's destination and scratch memory.
- **Console precedent:** a shipping console D3D12 runtime exposes an equivalent batched build entry point, which engines already target. It takes an array of build descriptions, each with its own postbuild descriptions.
- **Mesa's common builder**, `vk_cmd_build_acceleration_structures()` in `src/vulkan/runtime`, runs each pass for every build of the batch, then one barrier. Several Vulkan drivers use it.
- **AMD's open-source GPURT library** has a `BuildAccelStructs` entry point that takes an array. Its batcher runs "each phase for the entire batch, with one barrier in between each phase".
- **Engines already hold the batch.** UE5's RHI passes arrays of builds to the platform layer. Its Vulkan backend passes the array to `vkCmdBuildAccelerationStructuresKHR`. Its D3D12 backend loops over the array, calling `BuildRaytracingAccelerationStructure` with no barrier between calls.

---

## Goals

- Record many independent builds and updates in one call, with exactly the semantics of the same `BuildRaytracingAccelerationStructure` calls recorded back to back without barriers.
- Use the element shape that engines already target on console: a build description plus its own postbuild descriptions.
- Keep every per-build rule, and add only batch-level rules.
- Make the independence rules precise enough for the debug layer and GPU-based validation to check.
- Make the method available on every raytracing device without a capability check, through an exact runtime fallback.

---

## Non-Goals

- Ordering or dependencies inside a batch, such as a TLAS over BLASes of the same batch. See [Open Issues](#open-issues).
- Batch-level scratch memory.
- GPU-driven (indirect) classic builds. See [Future Work](#future-work-indirect-classic-builds).
- Batched copies. [EmitRaytracingAccelerationStructurePostbuildInfo](Raytracing.md#emitraytracingaccelerationstructurepostbuildinfo) already takes an array of acceleration structures.
- Clustered geometry and partitioned TLASes, which are built with [ExecuteIndirectRTASOperations](Raytracing2.md#executeindirectrtasoperations).
- Any change to build results, memory requirements or traversal.

---

## Overall Design

1. **One call, many builds.** `BuildRaytracingAccelerationStructures(NumDescs, pDescs, Flags)` takes an array of `D3D12_BUILD_RAYTRACING_ACCELERATION_STRUCTURE_BATCHED_DESC`. Each element holds one `D3D12_BUILD_RAYTRACING_ACCELERATION_STRUCTURE_DESC` and that build's postbuild information descriptions.
2. **Single-build semantics.** The call is equivalent to one `BuildRaytracingAccelerationStructure` call per element, with no barriers between them. The builds may run in any order and concurrently, as consecutive single builds and the operations of one `ExecuteIndirectRTASOperations` call already may.
3. **Independent builds.** No build of a batch may read or write memory that another build of the batch writes. In particular, a TLAS must not reference a BLAS built or updated in the same batch, which matches Vulkan.
4. **Per-build postbuild information.** Each element's postbuild descriptions mean what they mean in `BuildRaytracingAccelerationStructure`. They describe that element's destination, and may be written once every build of the batch has completed.
5. **No new capability.** The runtime implements the method on every raytracing device. Where the driver doesn't implement the new DDI, the runtime calls the per-build DDI once per element, which is exact.
6. **CPU-driven first.** A GPU-driven form is future work.

The element shape was chosen for four reasons:

- **(a) Portability.** It matches the console precedent, so engine code that already targets that entry point ports one to one.
- **(b) It is a superset of a batch-level postbuild form.** An application that wants one contiguous array of records, as `EmitRaytracingAccelerationStructurePostbuildInfo` writes, points element `i`'s descriptions at `base + i × recordSize`.
- **(c) It gives the simplest exact fallback.** Each element is passed unchanged to the existing per-build DDI.
- **(d) It maps onto the existing DDI.** The per-build DDI argument `D3D12DDIARG_BUILD_RAYTRACING_ACCELERATION_STRUCTURE_0054` already carries a build description and its postbuild descriptions.

---

### Design Questions

**Why not rely on the concurrency D3D12 already allows between consecutive builds?**
Because a driver would have to find the batch boundary itself, by deferring builds and tracking hazards (see [Problem Statement](#problem-statement)). An explicit batch removes that work, and lets the debug layer validate the contract.

**Why can't a TLAS reference a BLAS built in the same batch?**
Builders interleave the passes of a batch's builds, as Vulkan allows. Build the BLASes, issue a barrier, then build the TLASes. An optional ordering flag is an [open issue](#open-issues).

**Why per-build postbuild information rather than per batch?**
See reasons (a) to (d). A per-build form can express everything a per-batch form can, including batches whose builds want different information.

**Why is there no capability bit? Why not extend `ExecuteIndirectRTASOperations`?**
The [fallback](#availability-and-runtime-fallback) gives every raytracing device the method, at the cost of the loop an application would otherwise write. GPU-driven classic builds need GPU-side geometry descriptions and sizing from maximum counts, which is a larger change. This proposal is the CPU-driven step.

**What happens if one element is invalid?**
Nothing is partially recorded. Batch-level parameters are validated first, and an invalid call records nothing. Per-element rules are those of `BuildRaytracingAccelerationStructure`.

---

## API

### D3D12_BUILD_RAYTRACING_ACCELERATION_STRUCTURE_BATCHED_DESC

```c++
typedef struct D3D12_BUILD_RAYTRACING_ACCELERATION_STRUCTURE_BATCHED_DESC
{
    D3D12_BUILD_RAYTRACING_ACCELERATION_STRUCTURE_DESC Desc;
    UINT NumPostbuildInfoDescs;
    _In_reads_opt_(NumPostbuildInfoDescs)
        const D3D12_RAYTRACING_ACCELERATION_STRUCTURE_POSTBUILD_INFO_DESC* pPostbuildInfoDescs;
} D3D12_BUILD_RAYTRACING_ACCELERATION_STRUCTURE_BATCHED_DESC;
```

Member | Definition
--- | ---
`Desc` | The build, exactly as the `pDesc` parameter of `BuildRaytracingAccelerationStructure`. See [D3D12_BUILD_RAYTRACING_ACCELERATION_STRUCTURE_DESC](Raytracing.md#d3d12_build_raytracing_acceleration_structure_desc).
`NumPostbuildInfoDescs` | Number of postbuild information descriptions for this build; 0 if none are needed.
`pPostbuildInfoDescs` | Postbuild information about `Desc.DestAccelerationStructureData`, exactly as the parameter of the same name of `BuildRaytracingAccelerationStructure`. See [D3D12_RAYTRACING_ACCELERATION_STRUCTURE_POSTBUILD_INFO_DESC](Raytracing.md#d3d12_raytracing_acceleration_structure_postbuild_info_desc).

### D3D12_BUILD_RAYTRACING_ACCELERATION_STRUCTURES_FLAGS

```c++
typedef enum D3D12_BUILD_RAYTRACING_ACCELERATION_STRUCTURES_FLAGS
{
    D3D12_BUILD_RAYTRACING_ACCELERATION_STRUCTURES_FLAG_NONE = 0x0,
} D3D12_BUILD_RAYTRACING_ACCELERATION_STRUCTURES_FLAGS;
DEFINE_ENUM_FLAG_OPERATORS(D3D12_BUILD_RAYTRACING_ACCELERATION_STRUCTURES_FLAGS)
```

No flags are defined. `Flags` must be `D3D12_BUILD_RAYTRACING_ACCELERATION_STRUCTURES_FLAG_NONE`. The parameter reserves room for batch-level options, such as an ordering mode.

### BuildRaytracingAccelerationStructures

```c++
// On a new command list interface: ID3D12GraphicsCommandList15 in this draft
// (the interface number is assigned when the feature ships).
void BuildRaytracingAccelerationStructures(
    UINT NumDescs,
    _In_reads_(NumDescs) const D3D12_BUILD_RAYTRACING_ACCELERATION_STRUCTURE_BATCHED_DESC* pDescs,
    D3D12_BUILD_RAYTRACING_ACCELERATION_STRUCTURES_FLAGS Flags);
```

Parameter | Definition
--- | ---
`NumDescs` | Number of builds in the batch. May be 0 (see [Empty Batches](#empty-batches)). There is no maximum other than available memory.
`pDescs` | `NumDescs` elements. May be `NULL` if `NumDescs` is 0.
`Flags` | Must be `D3D12_BUILD_RAYTRACING_ACCELERATION_STRUCTURES_FLAG_NONE`.

The method can be called on direct and compute command lists, but not from bundles. CPU-side inputs, including the elements, their postbuild arrays and the geometry descriptions they point to, are not referenced after the call returns.

### Usage Example

```c++
// blas[i].Desc: one build per dirty BLAS, each with its own 256-byte-aligned scratch slice.
// Compaction sizes go to one contiguous UINT64 array, as EmitRaytracingAccelerationStructurePostbuildInfo writes it.
std::vector<D3D12_BUILD_RAYTRACING_ACCELERATION_STRUCTURE_BATCHED_DESC> blas(NumBlas);
std::vector<D3D12_RAYTRACING_ACCELERATION_STRUCTURE_POSTBUILD_INFO_DESC> compacted(NumBlas);
for (UINT i = 0; i < NumBlas; i++)
{
    blas[i].Desc = blasDescs[i];
    compacted[i] = { compactedSizes->GetGPUVirtualAddress() + i * sizeof(UINT64),
                     D3D12_RAYTRACING_ACCELERATION_STRUCTURE_POSTBUILD_INFO_COMPACTED_SIZE };
    blas[i].NumPostbuildInfoDescs = 1;
    blas[i].pPostbuildInfoDescs = &compacted[i];
}

ComPtr<ID3D12GraphicsCommandList15> list15;
if (SUCCEEDED(list->QueryInterface(IID_PPV_ARGS(&list15))))
    list15->BuildRaytracingAccelerationStructures(NumBlas, blas.data(),
                                                  D3D12_BUILD_RAYTRACING_ACCELERATION_STRUCTURES_FLAG_NONE);
else
    for (const auto& b : blas)          // the same work, one build at a time
        list->BuildRaytracingAccelerationStructure(&b.Desc, b.NumPostbuildInfoDescs, b.pPostbuildInfoDescs);

// Then one global barrier (BUILD_RAYTRACING_ACCELERATION_STRUCTURE sync, RTAS write -> RTAS read)
// before the TLAS batch that reads these BLASes.
```

---

## Semantics

### Equivalence to Single Builds

A call with `NumDescs` > 0 has the same effect as this sequence, recorded at the same point in the command list with nothing in between:

```c++
for (UINT i = 0; i < NumDescs; i++)
    BuildRaytracingAccelerationStructure(&pDescs[i].Desc, pDescs[i].NumPostbuildInfoDescs, pDescs[i].pPostbuildInfoDescs);
```

- Each element must meet every rule that `BuildRaytracingAccelerationStructure` places on its arguments: alignment, resource states, the update rules (including in-place updates), and the rule that a postbuild info type appears in at most one entry of the element's postbuild array. Different elements may request the same types.
- The batch must also be [independent](#batch-independence).
- In every respect this document doesn't address, the call behaves as the sequence above. This includes command list restrictions such as render passes, node masks and residency.

### Execution Order and Concurrency

The builds may execute in any order and concurrently, including any interleaving of their internal passes. Consecutive single builds without barriers already have this freedom, as do the operations of one [ExecuteIndirectRTASOperations](Raytracing2.md#executeindirectrtasoperations) call. An implementation may also execute a batch in parts.

### Batch Independence

For element `i`, with build description `D = pDescs[i].Desc`, define:

Range | Definition
--- | ---
`Dest(i)` | `D.DestAccelerationStructureData`, for the `ResultDataMaxSizeInBytes` that [GetRaytracingAccelerationStructurePrebuildInfo](Raytracing.md#getraytracingaccelerationstructureprebuildinfo) reports for `D.Inputs`.
`Scratch(i)` | `D.ScratchAccelerationStructureData`, for `ScratchDataSizeInBytes`, or `UpdateScratchDataSizeInBytes` when `PERFORM_UPDATE` is set.
`Source(i)` | For an update whose source and destination differ: the source acceleration structure. Otherwise empty.
`Inputs(i)` | All other GPU memory the build reads. This includes vertex, index, transform, AABB and instance-description data; arrays of instance pointers and the descriptions they point to; Opacity Micromap input data; the Opacity Micromap arrays a BLAS references; and the BLASes a TLAS's instances reference.
`Post(i, p)` | `pDescs[i].pPostbuildInfoDescs[p].DestBuffer`, for the size of that info type's output structure.

Let `Writes(i)` = `Dest(i)` ∪ `Scratch(i)`, and `Reads(i)` = `Source(i)` ∪ `Inputs(i)`. The batch is **independent** if, for all distinct elements `i` and `j`:

1. `Writes(i)` overlaps neither `Writes(j)` nor `Reads(j)`;
2. every `Post(i, p)` overlaps no other postbuild range of the batch, no `Writes(k)` of any element `k`, and no `Reads(j)`.

Reads may overlap reads. Builds may share vertex buffers or instance descriptions, and separate updates may share a source. Within one element, the existing single-build rules apply.

Rule 1 forbids, in particular:
- builds sharing scratch memory;
- a build writing another build's source or inputs;
- a TLAS that references a BLAS the batch builds or updates;
- a BLAS that references an Opacity Micromap array the batch builds.

If the batch isn't independent, the results of all its builds, and the contents of every range it writes, are undefined. Implementations must not depend on anything beyond these rules. For example, they must not assume that a batch's builds share a type, flags or size.

### Postbuild Information

- Each of an element's postbuild descriptions has its meaning in `BuildRaytracingAccelerationStructure`. It writes the information of its [type](Raytracing.md#d3d12_raytracing_acceleration_structure_postbuild_info_type) about `pDescs[i].Desc.DestAccelerationStructureData` to its `DestBuffer`, with the alignment, state and memory requirements of that parameter.
- Each record reflects its element's completed build. No barrier is needed between a build and its postbuild information.
- An implementation may write all of a batch's postbuild information after every build of the batch has completed, for example behind one internal barrier. Rule 2 of [Batch Independence](#batch-independence) keeps every postbuild destination clear of every build.

### Empty Batches

If `NumDescs` is 0, the call records and writes nothing, and `pDescs` isn't read. `Flags` must still be valid.

### Results and Determinism

Batching must not change any build's result. The acceleration structure that an element produces must behave as the one `BuildRaytracingAccelerationStructure` would produce from the same description on the same device and driver, as the [determinism rules](Raytracing.md#determinism-based-on-fixed-acceleration-structure-build-input) define. Neither its behavior nor its postbuild information may depend on the other builds in the batch or their order. Prebuild memory requirements are unchanged.

---

## Interactions

- **Barriers.** The call implies no barrier before, within or after the batch. Each access has the synchronization scope and access type of the same access in `BuildRaytracingAccelerationStructure`, including postbuild information written through that method's parameter.
  - With enhanced barriers, acceleration structure accesses use `D3D12_BARRIER_SYNC_BUILD_RAYTRACING_ACCELERATION_STRUCTURE`, with `D3D12_BARRIER_ACCESS_RAYTRACING_ACCELERATION_STRUCTURE_WRITE` and `_READ`.
  - With legacy barriers, UAV barriers synchronize the batch exactly as for single builds. See [Synchronizing acceleration structure memory writes/reads](Raytracing.md#synchronizing-acceleration-structure-memory-writesreads). Its pattern of "a single UAV barrier after one or more original acceleration structure builds" is what a batch makes explicit.
- **Resource states and memory restrictions** are unchanged. See [Acceleration structure memory restrictions](Raytracing.md#acceleration-structure-memory-restrictions).
- **Predication** doesn't apply, as for `BuildRaytracingAccelerationStructure`.
- **Updates**, in place or into a separate destination, may be mixed with builds. Each must meet the existing update rules. A batch can't write the same acceleration structure twice.
- **Opacity Micromaps.** On devices that support them, an element may build an Opacity Micromap array. A BLAS in the batch must not reference an array that the batch builds.
- **Other acceleration structure operations.** A batch is an ordinary acceleration structure write operation. It is synchronized with copies, postbuild emission, `ExecuteIndirectRTASOperations` and ray tracing exactly as single builds are. Types that `BuildRaytracingAccelerationStructure` rejects (clusters, cluster templates, clustered BLASes and partitioned TLASes) are rejected in a batch too.
- **PIX and tools.** A batch is one command list event, which tools may expand into its builds. A tool that doesn't support the method doesn't expose the new interface, so applications take their fallback path. Implementations that add their own markers around acceleration structure work should mark the batch as a whole, with its build count.

---

## Runtime Behavior

### Availability and Runtime Fallback

- The method requires `D3D12_RAYTRACING_TIER_1_0`, as `BuildRaytracingAccelerationStructure` does. Elements that use a feature of a higher tier, such as Opacity Micromaps, need that tier, as they do in single builds.
- There is no capability bit. On a raytracing device the method is available whenever the runtime exposes the new command list interface. Whether a driver batches natively isn't reported, and applications should batch either way.
- If the driver doesn't provide the [DDI function](#ddi-function), the runtime records the batch as one call of the per-build DDI per element, in array order, with each element's own postbuild descriptions and no barriers. The fallback is exact:
  - consecutive single builds without barriers already have the batch's execution semantics;
  - each element carries exactly one single build's arguments;
  - [batch independence](#batch-independence) keeps every postbuild destination clear of every other build.

### Runtime Validation

The call is invalid if:

- `Flags` is not `D3D12_BUILD_RAYTRACING_ACCELERATION_STRUCTURES_FLAG_NONE`;
- `NumDescs` > 0 and `pDescs` is `NULL`;
- the command list is a bundle, copy or video command list;
- the device doesn't support raytracing.

As with other invalid command list calls, an invalid call records nothing, and `Close` returns `E_INVALIDARG`. Each element gets the runtime validation that `BuildRaytracingAccelerationStructure` applies to its arguments.

### Debug Layer Validation

- Every check made for `BuildRaytracingAccelerationStructure`, applied to each element, including the rule that each postbuild type appears at most once per element. Messages name the element's index.
- Each runtime validation condition above, with its own message.
- [Batch independence](#batch-independence), for every range known on the CPU:
  - `Dest`, `Scratch` and `Source`;
  - BLAS vertex, index, transform and AABB ranges;
  - Opacity Micromap arrays named in geometry descriptions;
  - a TLAS's instance-description or instance-pointer array;
  - every postbuild destination.

  Messages name both elements and the kind of overlap, for example "scratch of element 3 overlaps scratch of element 7".

### GPU-Based Validation

Some reads are known only on the GPU: the BLAS addresses in instance descriptions, and instance descriptions reached through pointers. With GPU-based validation enabled, a TLAS build in a batch checks those addresses against the `Writes` ranges of the batch's other elements. It reports a TLAS that references a BLAS built or updated in the same batch.

---

## DDI

### DDI Function

The DDI version that introduces the feature appends one entry to the 3D command list function table:

```c++
typedef struct D3D12DDIARG_BUILD_RAYTRACING_ACCELERATION_STRUCTURES_0XXX
{
    UINT NumDescs;
    _In_reads_(NumDescs) CONST D3D12DDIARG_BUILD_RAYTRACING_ACCELERATION_STRUCTURE_0054* pDescs;
    UINT Flags;
} D3D12DDIARG_BUILD_RAYTRACING_ACCELERATION_STRUCTURES_0XXX;

typedef VOID ( APIENTRY* PFND3D12DDI_BUILD_RAYTRACING_ACCELERATION_STRUCTURES_0XXX )(
    D3D12DDI_HCOMMANDLIST, _In_ CONST D3D12DDIARG_BUILD_RAYTRACING_ACCELERATION_STRUCTURES_0XXX* );

typedef struct D3D12DDI_COMMAND_LIST_FUNCS_3D_0XXX
{
    // ... every entry of the previous version's table ...
    PFND3D12DDI_BUILD_RAYTRACING_ACCELERATION_STRUCTURES_0XXX pfnBuildRaytracingAccelerationStructures;
} D3D12DDI_COMMAND_LIST_FUNCS_3D_0XXX;
```

- Each `pDescs[i]` is the existing per-build DDI argument. Its `NumPostbuildInfoDescs` and `pPostbuildInfoDescs` carry element `i`'s postbuild descriptions. There are no batch-level postbuild fields.
- `Flags` has the API meaning, and is 0.
- The runtime calls the function only with `NumDescs` ≥ 1, after [runtime validation](#runtime-validation). It converts each element as it converts the argument of `pfnBuildRaytracingAccelerationStructure`, and the pointers are valid only for the duration of the call.
- The runtime may split a batch into several calls, in array order, to bound its temporary memory.

### Driver Requirements

- A driver that supports the DDI version may leave the entry `NULL`. The runtime then uses the [fallback](#availability-and-runtime-fallback), as it does for drivers of earlier DDI versions.
- A driver must execute a batch with the [semantics](#semantics) in this document. It may rely on batch independence, but not on any other property of the batch.
- A driver must not change any build's result because of batching (see [Results and Determinism](#results-and-determinism)).

---

## Implementation Notes

This section is informative.

- **Stage-interleaved builders**, such as Mesa's `vk_cmd_build_acceleration_structures()` and AMD's GPURT batcher, run each pass for every build of the batch, then one barrier. The pass count sets the barrier count, and the passes of small builds overlap. They implement the DDI by converting the elements and calling their array entry point.
  - They can go further: one dispatch per kernel variant across builds, and one pass that writes every element's postbuild information after a single barrier.
- **Drivers that defer builds today** can treat the call as a ready-made batch, with no copies, flush heuristics or hazard tracking inside it.
- **Simple implementations** can loop over their single-build path, which costs the same as the runtime fallback.
- **Batch-wide driver data**, such as a table of build arguments, is allocated like other internal command data. The call has no failure path beyond the command list's existing out-of-memory handling.

---

## Application Guidance

- **Batch whole groups.** Record all ready BLAS builds and updates in one call, each with its own scratch slice. Then issue a barrier, then record the TLAS builds in another call.
- **Request postbuild information in the batch.** For example, request `COMPACTED_SIZE` for the builds you will compact, rather than calling `EmitRaytracingAccelerationStructurePostbuildInfo` after a barrier. Point element `i`'s destination at `base + i × 8` to get the contiguous array that call would write.
- **Keep a fallback loop** for when `QueryInterface` for the new interface fails, for example under an older runtime or tool. The loop is the one in [Equivalence to Single Builds](#equivalence-to-single-builds).
- **Run the debug layer and GPU-based validation when adopting batches.** Content that omits barriers between dependent builds works on some implementations today. In a batch, that dependency is a reportable error.

---

## Test Plan

### Conformance Tests

Test | What it checks
--- | ---
`BatchedBuilds::Equivalence` | Random batches of 1 to 1024 elements covering BLASes of triangles (all vertex formats, 16- and 32-bit indices, transforms) and of AABBs; TLASes from arrays and from pointers; Opacity Micromap arrays where supported; builds, in-place updates and separate updates; and every build flag. Hits traced against the batch's results, and their order, match one-by-one builds of the same elements.
`BatchedBuilds::Postbuild` | Elements requesting zero to four postbuild types, at arbitrary destinations, with different types on different elements. Values equal those of single builds, and sentinel bytes around each destination are unchanged.
`BatchedBuilds::Empty` | `NumDescs` 0, with a `NULL` or non-`NULL` `pDescs`, writes nothing.
`BatchedBuilds::Large` | 4096 small builds; a batch containing one very large build; `COMPACTED_SIZE` from the batch driving `COMPACT` copies whose results trace identically.
`BatchedBuilds::InvalidCall` | Nonzero `Flags`, or `NULL` `pDescs` with a nonzero count, makes `Close` return `E_INVALIDARG`.

### Runtime and Debug Layer Tests

- **Without the DDI:** a mock driver receives one per-build call per element, in order, with each element's postbuild descriptions and no barriers.
- **With the DDI:** a mock driver receives the documented arguments, and an empty batch makes no call.
- **Debug layer:** each overlap kind in [Batch Independence](#batch-independence), a repeated postbuild type within an element, and invalid flags.
- **GPU-based validation:** a TLAS that references a BLAS built in the same batch.

---

## Future Work: Indirect Classic Builds

The raytracing specification lists [indirect builds for older acceleration structure operations](Raytracing2.md#indirect-builds-for-older-acceleration-structure-operations) as a potential future feature. A later proposal could add this operation as an operation type of `ExecuteIndirectRTASOperations`, with GPU-side build descriptions and counts. The batch semantics defined here (independence, any order and per-build postbuild information) are meant to carry over unchanged.

---

## Open Issues

1. **Interface and DDI numbers** are assigned at integration.
2. **Ordering flag.** Some existing batched builders already build a batch's bottom levels before its top levels. A flag could let one batch hold BLAS builds and the TLASes over them, executed in stages. Vulkan has no such ordering. The same idea is under consideration for `ExecuteIndirectRTASOperations`. It is left out until it shows a benefit over two batches and a barrier.
3. **Informational capability.** Should the device report whether batching is native? This draft adds no bit, because applications should batch either way.
4. **Batch-level scratch.** Would one scratch allocation per batch, smaller than the sum of the per-element sizes, help implementations? It would need a new prebuild query.
5. **Runtime splitting.** This draft lets the runtime split a batch into several DDI calls. Should drivers be guaranteed the whole batch instead?
6. **Runtime bypass.** `D3D12_BUILD_RAYTRACING_ACCELERATION_STRUCTURE_BATCHED_DESC` lists the members of `D3D12DDIARG_BUILD_RAYTRACING_ACCELERATION_STRUCTURE_0054` in the same order. That may allow a [runtime bypass](D3D12RuntimeBypass.md) entry point that takes the application's array directly. Open questions are whether the method should join the bypass list, and how the fallback and validation apply if it does.
7. **Invalid-call convention.** Confirm that dropping the call and failing `Close` with `E_INVALIDARG` matches the runtime's current handling of invalid raytracing calls.

---

## Change Log

| Version | Date | Description |
|---------|------|-------------|
| 0.1 | December 2026 | Initial draft. |
