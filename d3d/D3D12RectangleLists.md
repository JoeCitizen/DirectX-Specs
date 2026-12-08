# D3D12 Rectangle Lists<!-- omit in toc -->

Version 0.91 (draft for spec review)

This document proposes an optional D3D12 primitive topology, the rectangle list, in which three vertices describe one screen-aligned rectangle that is rasterized as a single primitive.

---

## Contents <!-- omit in toc -->

- [Summary](#summary)
- [Motivation](#motivation)
- [Goals](#goals)
- [Non-Goals](#non-goals)
- [Key Questions Answered](#key-questions-answered)
- [Definition of a Rect](#definition-of-a-rect)
  - [Primitive Assembly](#primitive-assembly)
  - [Vertex Positions Used for Rasterization](#vertex-positions-used-for-rasterization)
  - [Canonical Form](#canonical-form)
  - [The Covered Region](#the-covered-region)
  - [Conditions for Defined Behavior](#conditions-for-defined-behavior)
  - [Undefined Behavior](#undefined-behavior)
- [Interactions with the Pipeline](#interactions-with-the-pipeline)
  - [Rasterization Rules interaction](#rasterization-rules-interaction)
  - [Clipping interaction](#clipping-interaction)
  - [Viewport and Scissor interaction](#viewport-and-scissor-interaction)
  - [Attribute Interpolation interaction](#attribute-interpolation-interaction)
  - [Leading Vertex interaction](#leading-vertex-interaction)
  - [Helper Pixel and Derivative interaction](#helper-pixel-and-derivative-interaction)
  - [Cull State and IsFrontFace interaction](#cull-state-and-isfrontface-interaction)
  - [Fill Mode interaction](#fill-mode-interaction)
  - [Conservative Rasterization interaction](#conservative-rasterization-interaction)
  - [Depth, Depth Bias and Depth Bounds interaction](#depth-depth-bias-and-depth-bounds-interaction)
  - [Stencil interaction](#stencil-interaction)
  - [Multisampling interaction](#multisampling-interaction)
  - [Variable Rate Shading interaction](#variable-rate-shading-interaction)
  - [PrimitiveID interaction](#primitiveid-interaction)
  - [RenderTargetArrayIndex and ViewportArrayIndex interaction](#rendertargetarrayindex-and-viewportarrayindex-interaction)
  - [Clip and Cull Distance interaction](#clip-and-cull-distance-interaction)
  - [Barycentrics interaction](#barycentrics-interaction)
  - [Shader Stage interaction](#shader-stage-interaction)
  - [Stream Output interaction](#stream-output-interaction)
  - [View Instancing interaction](#view-instancing-interaction)
  - [Index Buffer and Strip Cut interaction](#index-buffer-and-strip-cut-interaction)
  - [Instancing and Indirect Draw interaction](#instancing-and-indirect-draw-interaction)
  - [Query and Pipeline Statistics interaction](#query-and-pipeline-statistics-interaction)
  - [Rasterizer Ordered Views interaction](#rasterizer-ordered-views-interaction)
- [Tiered Support](#tiered-support)
  - [Tier 1](#tier-1)
  - [Single-Primitive Rasterization](#single-primitive-rasterization)
- [API](#api)
  - [Primitive Topology](#primitive-topology)
  - [Primitive Topology Type](#primitive-topology-type)
  - [Capability Query](#capability-query)
  - [Pipeline State Rules](#pipeline-state-rules)
  - [Usage Example](#usage-example)
- [HLSL and DXIL](#hlsl-and-dxil)
- [DDI](#ddi)
  - [Topology Enums](#topology-enums)
  - [Capability Reporting](#capability-reporting)
  - [Pipeline State](#pipeline-state)
- [Validation](#validation)
  - [Runtime Validation](#runtime-validation)
  - [Debug Layer Validation](#debug-layer-validation)
- [Reference Rasterizer (WARP)](#reference-rasterizer-warp)
- [Implementation Notes](#implementation-notes)
  - [Native Rectangle Primitive](#native-rectangle-primitive)
  - [Bounding-Box Triangle Fill](#bounding-box-triangle-fill)
  - [Rectangle Primitive with Screen-Space Input](#rectangle-primitive-with-screen-space-input)
  - [Emulation with Two Triangles](#emulation-with-two-triangles)
- [Application Guidance](#application-guidance)
- [Test Plan](#test-plan)
  - [Conformance Tests](#conformance-tests)
  - [Functional and Unit Tests](#functional-and-unit-tests)
- [Open Issues](#open-issues)
- [Change Log](#change-log)

---

## Summary

A **rect** is a screen-aligned rectangle described by three of its corners. A **rect list** is a list of independent rects, three vertices each. The rasterizer fills the whole rectangle as one primitive, so there is no interior edge.

The feature adds:

- the primitive topology `D3D_PRIMITIVE_TOPOLOGY_RECTLIST`;
- the primitive topology type `D3D12_PRIMITIVE_TOPOLOGY_TYPE_RECT`;
- a capability, `D3D12_RECT_LIST_TIER`, and a performance property, `RectListRasterizedAsSinglePrimitive`.

The semantics are deliberately narrow. Hardware differs in how it defines a rectangle primitive, so this spec constrains what the application may submit until every known hardware interpretation produces the same pixels. Inside those constraints, behavior is fully defined. Outside them, it is undefined. The feature is implementable on all D3D12 hardware, natively or by emulation.

---

## Motivation

Modern renderers draw many screen-space rectangles: tiles for deferred lighting and material classification, screen-space reflection and subsurface tiles, shadow projection tiles, card and atlas updates, sprites for depth-of-field scattering, and generic "rasterize to rects" helpers. On D3D12 today each rectangle must be drawn as two triangles.

Two triangles cost more than one rectangle:

- **Overshading along the diagonal.** Pixel shaders run in 2x2 pixel quads. Every quad that the shared diagonal passes through is shaded once for each triangle, with the unused lanes running as helpers. For an N x N pixel tile, 2/N of its quads are shaded twice: +25% pixel-shader work for 8x8 tiles, +12.5% for 16x16. Tile passes are often pixel-shader bound, so this shows up directly in frame time.
- **Vertex work.** A rect needs 3 vertex shader invocations, where two non-indexed triangles need 6.
- **Interpolation seams.** The two triangles set up their interpolants independently. Results along the diagonal can differ in the last bits, which some content notices (for example, nearest-filtered blits).

Several APIs and platforms already expose a rectangle primitive, and some engines already have a code path for it. This feature lets those engines use the same path on D3D12.

---

## Goals

- Rasterize a screen-aligned rectangle as one primitive, with no interior edge and no pixel quad shaded twice.
- Define the semantics precisely: vertex count, which vertices are corners, coverage and edge rules, attribute interpolation, and interaction with every pipeline stage.
- Choose semantics that every D3D12 implementation can provide with identical observable results, either with native hardware support or with emulation.
- Make conformance testable, and give WARP a reference implementation.

---

## Non-Goals

- Rectangles that aren't screen-aligned, and general quads. Use triangles.
- Producing rects from geometry, tessellation, mesh or amplification shaders.
- Rects with a depth gradient, clipped rects, or rects with clip/cull distances.
- Wireframe or conservative rasterization of rects.
- A guarantee that rect lists are faster than triangles on every implementation. `RectListRasterizedAsSinglePrimitive` reports whether they are expected to be.

---

## Key Questions Answered

**Is a rect 3 points or 4?**
Three. Every three vertices form one rect; vertex `i` of rect `r` is vertex `3r + i` of the draw. The fourth corner is implied: `P3 = P0 + P2 - P1`. Vertices left over at the end of a draw (vertex count not a multiple of 3) are ignored, as for triangle lists.

**Is it the corners, or does the hardware take a bounding box?**
Both, by construction. The application must submit three corners of the rectangle, with **vertex 1 at the right-angle corner**: the edge from vertex 0 to vertex 1 and the edge from vertex 1 to vertex 2 are axis-aligned. Under that rule, the rectangle with corners `P0, P1, P2, P0 + P2 - P1` is exactly the bounding box of `P0, P1, P2`. Hardware that derives the fourth corner and hardware that rasterizes a bounding box therefore produce the same coverage. See [Canonical Form](#canonical-form).

**Which corner is vertex 0? Does winding matter?**
Either corner adjacent to vertex 1 may be vertex 0. The rect may face either way: any of the eight arrangements with vertex 1 at the right-angle corner is valid. Winding has no effect, because rects are always front-facing and are never culled.

**How are attributes interpolated?**
On the plane through the three vertices, extended over the whole rect. At the implied corner, an attribute's value is `A0 + A2 - A1`. All three vertices have `w = 1`, so perspective-correct and linear interpolation agree. See [Attribute Interpolation interaction](#attribute-interpolation-interaction).

**What is undefined?**
Anything outside the [conditions for defined behavior](#conditions-for-defined-behavior). That includes:
- three points that aren't three corners of an axis-aligned rectangle with vertex 1 at the corner;
- `w` other than 1, and unequal or out-of-range `z`;
- rects that overhang the viewport too far, or are too large.

Undefined results stay within the viewport and scissor rectangles, and never hang the device.

---

## Definition of a Rect

---

### Primitive Assembly

With `D3D_PRIMITIVE_TOPOLOGY_RECTLIST`, the input assembler forms a list of independent rects. Rect `r` uses vertices `3r`, `3r + 1` and `3r + 2` of the draw (after index buffer lookup), called **v0**, **v1** and **v2**.

If the vertex or index count isn't a multiple of 3, the trailing one or two vertices form an incomplete primitive. It is discarded, as for `D3D_PRIMITIVE_TOPOLOGY_TRIANGLELIST`. The vertex shader may or may not be invoked for them.

---

### Vertex Positions Used for Rasterization

For each vertex, let `(x, y, z, w)` be the clip-space position output by the vertex shader. Its render-target-space position `P = (X, Y)` comes from the usual perspective divide and viewport transform, then snapping to the rasterizer's fixed-point grid (16.8). This is the same process used for triangles. `Z` is the post-viewport-transform depth.

The rect conditions below constrain the clip-space values directly. Because `w` is 1 (condition 2), the divide is exact. The viewport transform and snapping are deterministic, so clip-space coordinates that are equal produce render-target coordinates that are equal.

---

### Canonical Form

The three vertices of a rect must be in **canonical form**: vertex 1 is the right-angle corner. Formally, one of these holds for the clip-space positions, compared as exact 32-bit floating-point values:

- `y0 == y1` and `x1 == x2` (the v0–v1 edge is horizontal, the v1–v2 edge is vertical); or
- `x0 == x1` and `y1 == y2` (the v0–v1 edge is vertical, the v1–v2 edge is horizontal).

Both orientations, and every mirror image of them, are allowed. All eight arrangements with v1 at the corner are valid:

```
  v0 ---- v1        v1 ---- v0        v2      (P3)       (P3)      v2
          |         |                 |                              |
  (P3)    v2        v2      (P3)      v1 ---- v0          v0 ---- v1

  ...and the same four with the roles of v0 and v2 exchanged.
```

Equality is exact equality of the clip-space values written by the vertex shader, before any transform. Equality after snapping isn't enough: some implementations complete the rectangle before snapping, and nearly-equal coordinates that snap together would complete a different fourth corner. Applications should compute coordinates that are meant to be equal with identical arithmetic. Two vertices that share a corner's X, for example, should derive it from the same expression.

A rect whose width or height is zero (`x0 == x1 == x2` or `y0 == y1 == y2`) is valid and covers no samples.

---

### The Covered Region

For a rect in canonical form, the **covered region** `R` is the axis-aligned rectangle:

```
R = [Xmin, Xmax) x [Ymin, Ymax)
Xmin = min(P0.X, P1.X, P2.X)    Xmax = max(P0.X, P1.X, P2.X)
Ymin = min(P0.Y, P1.Y, P2.Y)    Ymax = max(P0.Y, P1.Y, P2.Y)
```

This is both the bounding box of the three vertices and the rectangle with corners `P0`, `P1`, `P2` and the implied fourth corner `P3 = P0 + P2 - P1`. The half-open intervals come from the top-left rule (see [Rasterization Rules interaction](#rasterization-rules-interaction)).

---

### Conditions for Defined Behavior

The results of drawing a rect are defined only if all of the following hold:

1. **Canonical form.** The three vertices are in [canonical form](#canonical-form).
2. **Unit w.** The clip-space `w` of each vertex is exactly 1.0.
3. **Constant, in-range depth.** The three clip-space `z` values are equal, and `0 <= z <= 1`. This holds whatever the value of `DepthClipEnable`.
4. **Bounded position.** Let `V` be the viewport the rect uses (see [RenderTargetArrayIndex and ViewportArrayIndex interaction](#rendertargetarrayindex-and-viewportarrayindex-interaction)). Every `P.X` lies within `[V.TopLeftX - Mx, V.TopLeftX + V.Width + Mx]`, and every `P.Y` lies within `[V.TopLeftY - My, V.TopLeftY + V.Height + My]`. The margins are `Mx = min(1024, 64 * V.Width)` and `My = min(1024, 64 * V.Height)`.
5. **Bounded size.** `Xmax - Xmin` and `Ymax - Ymin` are each at most `D3D12_REQ_TEXTURE2D_U_OR_V_DIMENSION` (16384).
6. **Finite values.** No position component is NaN or infinite.
7. **One viewport.** If the vertex shader outputs `SV_ViewportArrayIndex`, all three vertices output the same value.

These conditions guarantee that no implementation needs to clip a rect, or to interpolate depth or `w` across it. The position margin is chosen to fit inside every known implementation's clip-free range (its guard band). A rect may overhang the viewport and the render target by up to the margin. For example, a tile at the edge of a view that extends past the viewport is valid. An application with larger rects can clamp them to the viewport: clamping a screen-aligned rectangle's corners to the viewport, and computing its attributes at the clamped corners, doesn't change what is visible.

---

### Undefined Behavior

If any condition in [Conditions for Defined Behavior](#conditions-for-defined-behavior) is violated, the following are undefined:

- the set of samples the rect covers, which may be empty, a triangle, a parallelogram, a bounding box or any other region;
- the values of its attributes, its depth and `SV_IsFrontFace`;
- whether it is counted in pipeline statistics.

Even then, the implementation must:

- keep rasterization within the viewport, scissor and render target bounds, as for any primitive;
- leave other primitives unaffected;
- not hang the GPU or remove the device.

The debug layer does not validate these conditions, because they depend on vertex shader outputs (see [Validation](#validation)).

---

## Interactions with the Pipeline

---

### Rasterization Rules interaction

A sample at render-target position `S` is covered by a rect if and only if:

```
Xmin <= S.X < Xmax   and   Ymin <= S.Y < Ymax
```

This is the [D3D Top-Left Rule](https://microsoft.github.io/DirectX-Specs/d3d/archive/D3D11_3_FunctionalSpec.htm#3.4.2.1%20Top-Left%20Rule) applied to the rect's four edges: the top and left edges are inclusive, and the bottom and right edges are exclusive. As a result:

- no sample is covered twice by one rect;
- when two rects share an edge, every sample on that edge is covered by exactly one of them.

The sample positions are the standard or programmable positions in effect, as for triangles.

---

### Clipping interaction

Rects are not clipped against the view volume. The [conditions for defined behavior](#conditions-for-defined-behavior) ensure that no clipping is needed: the rect is in front of the viewer (`w = 1`), inside the depth range, and within every implementation's clip-free position range.

An implementation is free to clip a valid rect internally (for example against a guard band), provided the coverage, attributes and depth it produces are those defined here. In particular, an implementation must not discard a valid rect because part of it lies outside the viewport or outside the `-w <= x, y <= w` clip volume.

---

### Viewport and Scissor interaction

As for every primitive, rasterization is limited to:
- the viewport, through the implicit viewport scissor (D3D11.3 functional spec §15.6–15.7), including its existing rounding of fractional viewport extents and the fringe it permits for fractional left and top extents;
- the scissor rectangle;
- the bounds of the render targets.

With multiple viewports, the viewport and scissor are selected as described in [RenderTargetArrayIndex and ViewportArrayIndex interaction](#rendertargetarrayindex-and-viewportarrayindex-interaction).

---

### Attribute Interpolation interaction

Each interpolated attribute `A` is evaluated on the plane through `(P0, A0)`, `(P1, A1)` and `(P2, A2)` in render-target space, extended over the whole covered region. At a position `S` inside the rect:

```
A(S) = b0 * A0 + b1 * A1 + b2 * A2
```

Here `(b0, b1, b2)` are the barycentric coordinates of `S` with respect to the triangle `P0 P1 P2`. They lie outside [0, 1] in the half of the rect beyond the v0–v2 diagonal. At the implied corner, `A(P3) = A0 + A2 - A1`. The derivatives of `A` are the plane's gradients and are constant across the rect.

Because `w` is 1 at every vertex, the `linear` (perspective-correct) and `noperspective` modes give the same result. The `centroid` and `sample` modifiers choose the evaluation position exactly as for triangles (see [Multisampling interaction](#multisampling-interaction)). Interpolator setup uses the snapped vertex positions, as for triangles.

`SV_Position` in the pixel shader behaves as for a triangle with the same three vertices. Its `z` is the rect's constant depth, and its `w` is 1.

---

### Leading Vertex interaction

For per-primitive values, the leading vertex of a rect is **v0**, as for triangle lists. This applies to `nointerpolation` attributes, `SV_RenderTargetArrayIndex`, `SV_ViewportArrayIndex` and `SV_ShadingRate`. The same value applies to the whole rect, including the implied half.

---

### Helper Pixel and Derivative interaction

Pixel shader derivatives, implicit level-of-detail selection and quad operations behave as if the rect were a single primitive covering `R`. Helper pixels run where a 2x2 quad overlaps the edge of `R`, as for any primitive. Because attribute values are planar across the rect, every quad sees the same interpolated values whether or not it straddles the v0–v2 diagonal.

Implementations that report `RectListRasterizedAsSinglePrimitive` form quads over the whole rect, so no quad is shaded more than once per rect. Implementations that report `FALSE` may shade quads along the v0–v2 diagonal twice. With single-sample rendering, or sample-frequency execution, the only effect is on implementation-defined behavior: wave intrinsics in pixel shaders, helper-lane counts and pipeline statistics. For multisampling with pixel-frequency execution, see [Multisampling interaction](#multisampling-interaction).

---

### Cull State and IsFrontFace interaction

Rects are always front-facing. `SV_IsFrontFace` is `TRUE` for every rect, whatever the order of its vertices and the value of `FrontCounterClockwise`.

`CullMode` must be `D3D12_CULL_MODE_NONE` in a pipeline whose primitive topology type is `D3D12_PRIMITIVE_TOPOLOGY_TYPE_RECT` (see [Pipeline State Rules](#pipeline-state-rules)). This keeps culling well defined without depending on vertex order. Existing rectangle primitives ignore the pipeline's cull mode and always report rects as front-facing, so any other `CullMode` value would be a state with no effect. Requiring `NONE` also keeps implementations from deriving `SV_IsFrontFace` from the cull mode instead of reading the rasterized facing.

---

### Fill Mode interaction

`FillMode` must be `D3D12_FILL_MODE_SOLID`. Wireframe rects are not defined.

---

### Conservative Rasterization interaction

`ConservativeRaster` must be `D3D12_CONSERVATIVE_RASTERIZATION_MODE_OFF`. A rect's coverage already follows its exact edges. Conservative rect rasterization may be defined in a later tier.

---

### Depth, Depth Bias and Depth Bounds interaction

A rect has a constant depth: the post-viewport-transform depth `Z` of its vertices. Depth testing, depth writes and the depth bounds test work as for triangles, using that depth. A pixel shader may output `SV_Depth` or a conservative-depth semantic as usual.

`DepthBias`, `DepthBiasClamp` and `SlopeScaledDepthBias` must be zero in a rect pipeline, and the pipeline must not be created with `D3D12_PIPELINE_STATE_FLAG_DYNAMIC_DEPTH_BIAS`. With constant depth there is no slope, and an application that needs a constant offset can add it to `z` in the vertex shader. This avoids relying on depth-bias behavior that some implementations define only for triangles.

`DepthClipEnable` may have either value. A valid rect is always inside the depth range (condition 3), so clipping and clamping never apply.

---

### Stencil interaction

Rects are front-facing, so all `FrontFace` stencil state applies to every rect: operations, function, read and write masks, and the front reference value where front and back references differ. The `BackFace` state is never used by rects.

---

### Multisampling interaction

Coverage is evaluated per sample using the [coverage rule](#rasterization-rules-interaction) at each sample position in effect. Sample masks, alpha-to-coverage, `SV_Coverage`, sample-frequency execution and `ForcedSampleCount` (target-independent rasterization) behave as for triangles, with these qualifications:

- **`RectListRasterizedAsSinglePrimitive` is `TRUE`:** the rect behaves as one primitive. With pixel-frequency execution, each pixel is shaded at most once per rect; `SV_Coverage` holds every covered sample of the pixel; centroid evaluation uses the rect's coverage of the pixel.
- **`RectListRasterizedAsSinglePrimitive` is `FALSE`:** with pixel-frequency execution, a pixel crossed by the v0–v2 diagonal may be shaded twice, as if the rect were the two triangles `v0 v1 v2` and `v0 v2 v3` sharing that edge. Each invocation then sees only its triangle's samples in `SV_Coverage` and evaluates centroid attributes accordingly. Together the invocations cover exactly the rect's samples, once each. This is the only functional difference between the two kinds of implementation.

---

### Variable Rate Shading interaction

Per-draw shading rates, screen-space shading-rate images and combiners work as for triangles. A per-primitive rate written to `SV_ShadingRate` by the vertex shader is taken from the leading vertex (v0) and applies to the whole rect.

---

### PrimitiveID interaction

`SV_PrimitiveID` counts rects. It is 0 for the first rect of each instance and increases by 1 for each later rect, following the existing rules for list topologies. Both halves of a rect have the same `SV_PrimitiveID` value.

---

### RenderTargetArrayIndex and ViewportArrayIndex interaction

A vertex shader may output `SV_RenderTargetArrayIndex` and `SV_ViewportArrayIndex`, subject to the existing `VPAndRTArrayIndexFromAnyShaderFeedingRasterizerSupportedWithoutGSEmulation` capability. The value comes from the leading vertex. If `SV_ViewportArrayIndex` is output, all three vertices must output the same value ([condition 7](#conditions-for-defined-behavior)). That viewport, and its scissor rectangle, apply to the rect.

---

### Clip and Cull Distance interaction

The vertex shader of a rect pipeline must not output `SV_ClipDistance` or `SV_CullDistance`. Rects are not clipped, so these would have no defined meaning (see [Pipeline State Rules](#pipeline-state-rules)).

---

### Barycentrics interaction

The pixel shader of a rect pipeline must not read `SV_Barycentrics` or use `GetAttributeAtVertex`. The barycentrics of the implied half aren't defined in a way that every implementation can provide. This may be relaxed in a later tier.

---

### Shader Stage interaction

A rect pipeline has a vertex shader and an optional pixel shader. Hull, domain, geometry, amplification and mesh shaders are not allowed. Rects are produced only by the input assembler. A pipeline without a pixel shader (for example, depth-only) is allowed.

---

### Stream Output interaction

Stream output is not allowed in a rect pipeline.

---

### View Instancing interaction

View instancing is not allowed in a rect pipeline: `ViewInstanceCount` must be 0. This may be relaxed in a later tier.

---

### Index Buffer and Strip Cut interaction

Indexed draws work as for triangle lists. The strip-cut value behaves as it does for other list topologies: a cut ends the current rect early, making it an incomplete primitive that is discarded, and primitive assembly restarts after the cut.

---

### Instancing and Indirect Draw interaction

`DrawInstanced`, `DrawIndexedInstanced` and `ExecuteIndirect` draw arguments work with rect lists unchanged. `SV_VertexID` and `SV_InstanceID` are unchanged. A common pattern is one rect per instance: a non-indexed draw with 3 vertices per instance, generating positions from `SV_VertexID` and data from `SV_InstanceID`.

---

### Query and Pipeline Statistics interaction

Occlusion queries behave as for triangles. They count the samples of the rect's coverage that pass the depth and stencil tests and aren't otherwise discarded.

For pipeline statistics:

- `IAVertices` counts vertices as for any topology.
- `IAPrimitives` counts complete rects.
- `VSInvocations` is as for any topology.
- `GSInvocations`, `GSPrimitives`, `CInvocations`, `CPrimitives` and `PSInvocations` are implementation-dependent for rects. An implementation may count one or two primitives per rect.

---

### Rasterizer Ordered Views interaction

Rasterizer ordered views order rects in API order, as for triangles. One rect never covers a sample twice.

---

## Tiered Support

```c++
typedef enum D3D12_RECT_LIST_TIER
{
    D3D12_RECT_LIST_TIER_NOT_SUPPORTED = 0,
    D3D12_RECT_LIST_TIER_1 = 1,
} D3D12_RECT_LIST_TIER;
```

---

### Tier 1

The rect list topology is supported with all the semantics and restrictions in this document. Any D3D12 implementation can support Tier 1, natively or by emulation (see [Implementation Notes](#implementation-notes)).

---

### Single-Primitive Rasterization

`RectListRasterizedAsSinglePrimitive` is `TRUE` if the implementation rasterizes each rect as one primitive: it never splits a rect into several primitives, and it forms pixel quads over the whole rect. It is `FALSE` if the implementation may split rects into two triangles, for example to emulate them.

The property is mainly about performance. A rect drawn as one primitive shades no 2x2 quad twice and needs no extra primitive processing. Its only functional effect is the multisampling behavior described in [Multisampling interaction](#multisampling-interaction).

- Applications that adopt rect lists for performance, or that rely on single-primitive multisample shading, should check this value.
- Applications that adopt them for convenience or portability can rely on Tier 1 alone.

The property can only be `TRUE` when `RectListTier` is at least `D3D12_RECT_LIST_TIER_1`. The precedent for a capability that reports emulation is `VPAndRTArrayIndexFromAnyShaderFeedingRasterizerSupportedWithoutGSEmulation`.

---

## API

---

### Primitive Topology

```c++
typedef enum D3D_PRIMITIVE_TOPOLOGY
{
    // ... existing values
    D3D_PRIMITIVE_TOPOLOGY_RECTLIST = 17,
} D3D_PRIMITIVE_TOPOLOGY;
```

Set with `ID3D12GraphicsCommandList::IASetPrimitiveTopology`. It is valid only with a pipeline whose primitive topology type is `D3D12_PRIMITIVE_TOPOLOGY_TYPE_RECT`, and only on devices that report Tier 1 or higher.

---

### Primitive Topology Type

```c++
typedef enum D3D12_PRIMITIVE_TOPOLOGY_TYPE
{
    D3D12_PRIMITIVE_TOPOLOGY_TYPE_UNDEFINED = 0,
    D3D12_PRIMITIVE_TOPOLOGY_TYPE_POINT = 1,
    D3D12_PRIMITIVE_TOPOLOGY_TYPE_LINE = 2,
    D3D12_PRIMITIVE_TOPOLOGY_TYPE_TRIANGLE = 3,
    D3D12_PRIMITIVE_TOPOLOGY_TYPE_PATCH = 4,
    D3D12_PRIMITIVE_TOPOLOGY_TYPE_RECT = 19,
} D3D12_PRIMITIVE_TOPOLOGY_TYPE;
```

The type is set in `D3D12_GRAPHICS_PIPELINE_STATE_DESC::PrimitiveTopologyType`, in a `D3D12_PIPELINE_STATE_SUBOBJECT_TYPE_PRIMITIVE_TOPOLOGY` subobject, or in a state object's primitive topology subobject for generic programs.

A separate topology type is needed because the driver must know at pipeline creation that the pipeline draws rects. Several implementations need that to configure culling, facing, clipping or the pre-rasterization stage (see [Implementation Notes](#implementation-notes)).

The enum values are chosen to match those already used by existing implementations of rectangle lists, so that layered implementations can pass them through unchanged. See [Open Issues](#open-issues).

---

### Capability Query

```c++
typedef enum D3D12_FEATURE
{
    // ... existing values
    D3D12_FEATURE_D3D12_OPTIONS26 = /* assigned at integration */,
} D3D12_FEATURE;

typedef struct D3D12_FEATURE_DATA_D3D12_OPTIONS26
{
    [annotation("_Out_")] D3D12_RECT_LIST_TIER RectListTier;
    [annotation("_Out_")] BOOL RectListRasterizedAsSinglePrimitive;
} D3D12_FEATURE_DATA_D3D12_OPTIONS26;
```

During preview, the same two fields are reported in `D3D12_FEATURE_DATA_D3D12_OPTIONS_PREVIEW`. The final options number is assigned when the feature ships.

---

### Pipeline State Rules

A pipeline whose primitive topology type is `D3D12_PRIMITIVE_TOPOLOGY_TYPE_RECT` must meet all of the following. Pipeline creation fails with `E_INVALIDARG` otherwise.

| Rule | Reason |
|---|---|
| The device reports `D3D12_RECT_LIST_TIER_1` or higher | capability |
| A vertex shader is present; no hull, domain, geometry, amplification or mesh shader | rects come only from the input assembler |
| No stream output | [Stream Output interaction](#stream-output-interaction) |
| `ViewInstanceCount` is 0 | [View Instancing interaction](#view-instancing-interaction) |
| `FillMode` is `D3D12_FILL_MODE_SOLID` | [Fill Mode interaction](#fill-mode-interaction) |
| `CullMode` is `D3D12_CULL_MODE_NONE` | [Cull State and IsFrontFace interaction](#cull-state-and-isfrontface-interaction) |
| `ConservativeRaster` is `D3D12_CONSERVATIVE_RASTERIZATION_MODE_OFF` | [Conservative Rasterization interaction](#conservative-rasterization-interaction) |
| `DepthBias`, `DepthBiasClamp` and `SlopeScaledDepthBias` are 0, and `D3D12_PIPELINE_STATE_FLAG_DYNAMIC_DEPTH_BIAS` isn't set | [Depth, Depth Bias and Depth Bounds interaction](#depth-depth-bias-and-depth-bounds-interaction) |
| The vertex shader outputs no `SV_ClipDistance` or `SV_CullDistance` | [Clip and Cull Distance interaction](#clip-and-cull-distance-interaction) |
| The pixel shader doesn't use barycentrics (`SV_Barycentrics` or `GetAttributeAtVertex`) | [Barycentrics interaction](#barycentrics-interaction) |

`MultisampleEnable`, `AntialiasedLineEnable` and the line rasterization mode have no effect on rects.

---

### Usage Example

```c++
D3D12_FEATURE_DATA_D3D12_OPTIONS26 options = {};
bool rects = SUCCEEDED(device->CheckFeatureSupport(D3D12_FEATURE_D3D12_OPTIONS26, &options, sizeof(options)))
    && options.RectListTier >= D3D12_RECT_LIST_TIER_1
    && options.RectListRasterizedAsSinglePrimitive;   // using rects for performance

D3D12_GRAPHICS_PIPELINE_STATE_DESC desc = { /* ... */ };
desc.PrimitiveTopologyType = rects ? D3D12_PRIMITIVE_TOPOLOGY_TYPE_RECT
                                   : D3D12_PRIMITIVE_TOPOLOGY_TYPE_TRIANGLE;
desc.RasterizerState.CullMode = D3D12_CULL_MODE_NONE;
// ... create the pipeline ...

cmdList->IASetPrimitiveTopology(rects ? D3D_PRIMITIVE_TOPOLOGY_RECTLIST
                                      : D3D_PRIMITIVE_TOPOLOGY_TRIANGLELIST);
cmdList->DrawInstanced(rects ? 3 : 6, tileCount, 0, 0);
```

```hlsl
// One tile per instance. Vertices 0..2 are the canonical rect: v0 = top-left, v1 = top-right (the corner),
// v2 = bottom-right. Vertices 3..5 complete the second triangle for the triangle-list path.
float4 TileVS(uint vertexId : SV_VertexID, uint instanceId : SV_InstanceID) : SV_Position
{
    uint2 tile = LoadTile(instanceId);
    uint2 corner = tile * TILE_SIZE;
    corner.x += (vertexId == 1 || vertexId == 2 || vertexId == 4) ? TILE_SIZE : 0;
    corner.y += (vertexId == 2 || vertexId == 4 || vertexId == 5) ? TILE_SIZE : 0;
    float2 ndc = float2(corner) * InvViewSize * float2(2, -2) + float2(-1, 1);
    return float4(ndc, 0.5, 1);
}
```

The same vertex shader serves both paths. Vertices 0, 1 and 2 are in canonical form, vertices 0, 1, 2 and 3, 4, 5 are two triangles, and every shared coordinate comes from the same expression.

---

## HLSL and DXIL

No HLSL or DXIL changes are required, and no shader model is required beyond what the pipeline otherwise needs. Existing vertex and pixel shaders can be used in rect pipelines, subject to the [Pipeline State Rules](#pipeline-state-rules) on clip/cull distances and barycentrics.

The runtime enforces those two rules using information already present in shader bytecode: the vertex shader's output signature, and the pixel shader's input signature and shader feature flags.

---

## DDI

---

### Topology Enums

```c++
typedef enum D3D12DDI_PRIMITIVE_TOPOLOGY
{
    // ... existing values
    D3D12DDI_PRIMITIVE_TOPOLOGY_RECTLIST = 17,
} D3D12DDI_PRIMITIVE_TOPOLOGY;

typedef enum D3D12DDI_PRIMITIVE_TOPOLOGY_TYPE
{
    // ... existing values
    D3D12DDI_PRIMITIVE_TOPOLOGY_TYPE_RECT = 19,
} D3D12DDI_PRIMITIVE_TOPOLOGY_TYPE;
```

The runtime passes these values only to drivers that report `D3D12DDI_RECT_LIST_TIER_1` or higher.

---

### Capability Reporting

Drivers report support through `D3D12DDICAPS_TYPE_OPTIONS_01NN` (the DDI version that introduces this feature). The `D3D12DDI_D3D12_OPTIONS_DATA_01NN` structure carries forward every field of the previous version and appends:

```c++
typedef enum D3D12DDI_RECT_LIST_TIER
{
    D3D12DDI_RECT_LIST_TIER_NOT_SUPPORTED = 0,
    D3D12DDI_RECT_LIST_TIER_1 = 1,
} D3D12DDI_RECT_LIST_TIER;

typedef struct D3D12DDI_D3D12_OPTIONS_DATA_01NN
{
    // Same fields as the previous D3D12DDI_D3D12_OPTIONS_DATA version.
    D3D12DDI_RECT_LIST_TIER RectListTier;
    BOOL RectListRasterizedAsSinglePrimitive;
} D3D12DDI_D3D12_OPTIONS_DATA_01NN;
```

Drivers built against an earlier DDI version are treated as `D3D12DDI_RECT_LIST_TIER_NOT_SUPPORTED`. The runtime reports `RectListRasterizedAsSinglePrimitive` as `FALSE` whenever the tier is `NOT_SUPPORTED`.

---

### Pipeline State

No new pipeline state fields are added. The driver sees `D3D12DDI_PRIMITIVE_TOPOLOGY_TYPE_RECT` in the existing primitive topology type at pipeline creation, for both pipeline state streams and state objects. Every pipeline-time adjustment an implementation needs (culling, facing, clipping or pre-rasterization setup) is made from that.

The runtime validates the [Pipeline State Rules](#pipeline-state-rules) before calling the driver, so drivers never receive a rect pipeline that breaks them.

---

## Validation

---

### Runtime Validation

Always on:

- Pipeline creation fails with `E_INVALIDARG` if the primitive topology type is `D3D12_PRIMITIVE_TOPOLOGY_TYPE_RECT` and any [Pipeline State Rule](#pipeline-state-rules) is broken. This applies to `CreateGraphicsPipelineState`, `CreatePipelineState` and state objects that contain generic programs.
- `CheckFeatureSupport` reports the capability as described in [Capability Query](#capability-query).

---

### Debug Layer Validation

- **Draw time:**
  - `D3D_PRIMITIVE_TOPOLOGY_RECTLIST` with a pipeline whose type isn't `D3D12_PRIMITIVE_TOPOLOGY_TYPE_RECT`, or the reverse, is an error. This reuses the existing primitive-topology/pipeline mismatch message.
  - Setting `D3D_PRIMITIVE_TOPOLOGY_RECTLIST` on a device that doesn't support rect lists is an error, with a new message `PRIMITIVE_TOPOLOGY_RECT_LISTS_NOT_SUPPORTED`.
- **Pipeline creation:** a specific message for each [Pipeline State Rule](#pipeline-state-rules), naming the rule that failed.
- **Not validated:**
  - canonical form, unit `w`, constant `z`, the position and size bounds and a common viewport index, because they depend on vertex shader outputs;
  - a vertex count that isn't a multiple of 3. That case is well defined, and some engines rely on it.

A GPU-based validation check for the [conditions for defined behavior](#conditions-for-defined-behavior) is possible but is not part of this proposal.

---

## Reference Rasterizer (WARP)

WARP reports `D3D12_RECT_LIST_TIER_1`. Its first implementation uses the [two-triangle emulation](#emulation-with-two-triangles) and reports `RectListRasterizedAsSinglePrimitive = FALSE`:

1. Primitive assembly forms rects from three vertices, discards incomplete ones and applies strip cuts as for triangle lists.
2. Each rect is split into the two triangles (v0, v1, v2) and (v0, v2, v3), where v3 = v0 + (v2 − v1) for interpolated values and v0's values are used for everything else. The triangles share the v0–v2 diagonal, so the top-left rule gives the box exactly. No clipping is done.
3. Both triangles are rasterized as front-facing, whatever their winding. Per-primitive values come from v0, and both triangles carry the rect's `SV_PrimitiveID`.

This makes WARP the reference for the multisampling behavior defined for implementations that report `FALSE`. A later WARP may rasterize the box as one primitive, forming quads over the whole box as described in [Single-Primitive Rasterization](#single-primitive-rasterization), and report `TRUE`. Conformance tests don't compare against WARP: they compute the expected result from this spec, for both values of the property.

For a rect outside the [conditions for defined behavior](#conditions-for-defined-behavior), WARP rasterizes the two triangles above, clipped to the viewport and scissor. That choice is not normative.

---

## Implementation Notes

This section is informative. It describes how implementations with different hardware can meet the spec.

---

### Native Rectangle Primitive

Some hardware has a rectangle primitive that takes three vertices and rasterizes their bounding box, or the rectangle completed from them. Either way, a canonical-form rect is mapped directly. Points for the implementer to check:

- the rectangle primitive is not clipped, which the conditions allow;
- face culling is ignored for rects, or is disabled for rect pipelines;
- flat attributes come from v0;
- `SV_PrimitiveID` counts rects;
- `SV_IsFrontFace` reads `TRUE`. A shader compiler that folds `SV_IsFrontFace` from the static cull mode must treat rect pipelines as `CULL_MODE_NONE` and read the rasterized facing.

Where the primitive shader or culling stage operates on vertex triples, its face and zero-area culling must be disabled for rect pipelines. A rect's three vertices form a triangle of half the rect's area, whose orientation is arbitrary.

Such an implementation reports `RectListRasterizedAsSinglePrimitive = TRUE`.

---

### Bounding-Box Triangle Fill

Some hardware can rasterize a triangle by filling its screen-space bounding box, with barycentrics extended outside [0, 1]. For a canonical-form rect, the bounding box of the triangle `v0 v1 v2` is the rect. The implementation:

- draws the rect list as a triangle list with the bounding-box fill mode enabled;
- disables face culling for rect pipelines;
- makes `SV_IsFrontFace` read `TRUE` (for example, by replacing it with a constant when compiling the pixel shader for a rect pipeline);
- makes stencil follow the front-face state whatever the triangle's winding, by programming all back-face stencil state (operations, function, masks and reference) equal to the front-face state;
- relies on the conditions for defined behavior to ensure no rect needs clipping. Some bounding-box modes discard a triangle that would need clipping; the position margin in condition 4 is chosen to stay inside such guard bands.

Such an implementation reports `RectListRasterizedAsSinglePrimitive = TRUE`.

---

### Rectangle Primitive with Screen-Space Input

Some hardware has a rectangle primitive that requires positions already in screen space, with `w = 1`, the viewport transform disabled and no clipping. The fourth corner is derived from the three given vertices, with vertex 1 as the corner, and attribute planes are set up from those three vertices. The implementation can:

- apply the viewport transform at the end of the vertex shader when compiling for a rect pipeline, reading the current viewports from driver-managed constants. Because `w` is 1, there is nothing to divide, and `SV_Position.w` keeps its value. Condition 7 makes each vertex's own viewport index the rect's viewport;
- disable the hardware viewport transform, clipping and perspective divide for rect pipelines;
- apply the implicit viewport scissor by intersecting the scissor rectangle with the viewport's rounded extents;
- clamp depth to the viewport depth range as usual.

The conditions for defined behavior (unit `w`, constant in-range `z`, exactly equal shared coordinates, bounded position and size, one viewport) are what make this mapping exact. Such an implementation reports `RectListRasterizedAsSinglePrimitive = TRUE`.

---

### Emulation with Two Triangles

Hardware with none of the above can emulate rects with a driver-inserted stage after the vertex shader (a geometry-shader-like stage or a primitive shader), which turns each rect into two triangles:

- triangle 1 is `v0, v1, v2`;
- triangle 2 is `v0, v2, v3`. For every interpolated output that differs between the vertices, `v3` is computed as `A0 + (A2 - A1)`; that order avoids overflow when the values are large and equal. Outputs that are equal across the three vertices, including the position's `z` and `w`, are copied;
- `nointerpolation` and per-primitive outputs of all emitted vertices take v0's values;
- `SV_PrimitiveID` passes through from the rect, so both triangles carry the same value;
- culling is disabled, `SV_IsFrontFace` reads `TRUE`, and stencil uses the front-face state. Either emit both triangles in the winding that is front-facing for the pipeline (choosing the vertex order from the rect's orientation), or program all back-face stencil state equal to the front-face state.

The two triangles share the v0–v2 diagonal, and the top-left rule assigns every sample on it to exactly one triangle, so coverage matches a single rect. Attribute planes match within interpolation precision. Quads along the diagonal are shaded twice, and under multisampling pixels on the diagonal may be shaded twice (see [Multisampling interaction](#multisampling-interaction)). Such an implementation therefore reports `RectListRasterizedAsSinglePrimitive = FALSE`. It still supports Tier 1, which keeps rect-list content portable to it.

---

## Application Guidance

- **Submit canonical rects.** Put the right-angle corner at vertex 1, and compute coordinates meant to be equal with the same expression. The [usage example](#usage-example) shows a vertex shader that serves both the rect path and the triangle path.
- **Use `w = 1` and constant `z`.** Give all three vertices `w = 1` and the same `z`, inside the depth range. Use `CULL_MODE_NONE`, solid fill and zero depth bias.
- **Some overhang is fine.** Tiles at the edge of a view may extend past the viewport, by up to the [position margin](#conditions-for-defined-behavior). Clamp larger rects, such as projected bounding boxes, to the viewport first.
- **Leftover vertices are ignored.** A draw with `n` vertices between strip cuts produces `floor(n / 3)` rects. Indirect draws that use 4 or 5 vertices per instance still draw exactly one rect per instance.
- **Check the performance property.** Enable rects for performance only when `RectListRasterizedAsSinglePrimitive` is `TRUE`.

---

## Test Plan

---

### Conformance Tests

Each test runs on hardware and WARP, and is skipped when `RectListTier` is `NOT_SUPPORTED`. Every test compares against a reference computed from this spec. Attribute comparisons use the standard interpolation tolerance.

| Test | What it checks |
|---|---|
| `RectList::Caps` | `CheckFeatureSupport` results are consistent. `RectListRasterizedAsSinglePrimitive` is `FALSE` when the tier is `NOT_SUPPORTED`. |
| `RectList::Coverage` | Rects in all 8 canonical arrangements, at pixel-aligned and sub-pixel (1/256) positions, including edges through sample positions. Coverage equals the half-open box exactly. Includes coordinates that differ by less than one sub-pixel step: they are not canonical, and the test only checks that they stay bounded. |
| `RectList::SharedEdges` | Grids of abutting rects. With additive blending, every covered sample's count is exactly 1, with no gaps or double coverage. With a distinct colour per rect, each sample on a shared edge belongs to the rect below or to the right, as the top-left rule requires. |
| `RectList::Interpolation` | `linear`, `noperspective`, `centroid` and `sample` attributes, including the implied half and corner. Constant attributes of large magnitude (near the float32 maximum) stay finite and exact. |
| `RectList::Flat` | Distinct `nointerpolation` values per vertex: the whole rect shows v0's values. |
| `RectList::PrimitiveID` | One ID per rect, per instance, for `DrawInstanced`, `DrawIndexedInstanced` and `ExecuteIndirect`. |
| `RectList::Facing` | `SV_IsFrontFace` is `TRUE` for every arrangement and either `FrontCounterClockwise`. Front-face stencil state applies, including distinct front and back reference values and masks. |
| `RectList::VertexCount` | Vertex and index counts that aren't multiples of 3 (4, 5, 7); strip cuts within a rect. Only complete rects are drawn. |
| `RectList::Derivatives` | `ddx`/`ddy` of attributes are constant across the rect; texture LOD in the implied half matches the rest of the rect. |
| `RectList::ViewportScissor` | Rects overhanging the viewport by up to the margin, with large and tiny (1x1) viewports; fractional viewport extents; multiple viewports with `SV_ViewportArrayIndex`; render target arrays with `SV_RenderTargetArrayIndex`; scissor rectangles smaller and larger than the viewport. |
| `RectList::Multisample` | 2x, 4x, 8x and 16x with standard and programmable sample positions; `ForcedSampleCount`; sample masks; per-sample coverage at sub-pixel edges. Sample-frequency results must match the single-primitive model on every implementation. Pixel-frequency `SV_Coverage`, centroid and invocation counts must match it when `RectListRasterizedAsSinglePrimitive` is `TRUE`, and the two-triangle model otherwise. |
| `RectList::Depth` | Constant-depth test and write, `DepthClipEnable` on and off, the depth bounds test, `SV_Depth` export. |
| `RectList::Queries` | Occlusion query counts equal the passing samples, including fully and partly occluded rects. `IAPrimitives` counts complete rects. |
| `RectList::VRS` | Per-draw, image-based and per-primitive (v0) shading rates. |
| `RectList::PipelineRules` | Each [Pipeline State Rule](#pipeline-state-rules) violation fails creation; valid rect pipelines succeed, through pipeline state streams and state objects. |
| `RectList::NotSupported` | On devices without support, rect pipeline creation fails. |

---

### Functional and Unit Tests

- Runtime unit tests for each pipeline-creation rule, for `CheckFeatureSupport` and for the DDI caps plumbing.
- Debug layer tests for the draw-time mismatch messages (both directions) and `PRIMITIVE_TOPOLOGY_RECT_LISTS_NOT_SUPPORTED`.
- WARP tests for the conformance list above.

---

## Open Issues

1. **Enum values.** This draft uses 17 for the topology and 19 for the topology type, matching existing implementations of rectangle lists. A dense topology-type value (5) is the alternative; layered implementations would then need a translation.
2. **CullMode.** This draft requires `CULL_MODE_NONE`. The alternative is to ignore `CullMode` for rects, which is friendlier to content ported from APIs that ignore it, but leaves a state with no effect.
3. **Depth gradient.** Some implementations interpolate depth on the rect's plane and others don't. A later tier could allow a depth gradient where every implementation interpolates `Z` on the plane.
4. **Later tiers.** Candidates are:
   - rect output from geometry, mesh and amplification shaders;
   - view instancing;
   - barycentrics;
   - clip distances;
   - conservative rasterization.
5. **Performance property granularity.** Whether a single `RectListRasterizedAsSinglePrimitive` is enough, or whether implementations need to describe partial native support.
6. **Feature level.** Whether a future feature level should require Tier 1, which any implementation can provide by emulation.
7. **Unit w.** Some implementations need `w = 1` in hardware, and they can only provide it exactly, including `SV_Position.w`, when the application supplies it. Allowing any equal positive `w` would need those implementations to lower `SV_Position.w` in the pixel shader.
8. **Position margin.** The margin in condition 4 (the smaller of 1024 pixels and 64 viewport widths or heights) is provisional. It is chosen to fit inside known clip-free ranges, including guard bands that scale with the viewport. IHVs to confirm, or to supply a larger common value.
9. **Multisample shading with emulation.** Implementations that split rects can shade a diagonal pixel twice under multisampling with pixel-frequency execution. The alternative is to forbid that combination in Tier 1, which would make `RectListRasterizedAsSinglePrimitive` purely a performance property.

---

## Change Log

| Version | Date | Description |
|---------|------|-------------|
| 0.9 | December 2026 | Initial draft for spec review. Canonical form is defined on exact clip-space values; `w` must be 1; the position bound is relative to the viewport; one viewport per rect; dynamic depth bias is excluded; the multisampling behavior of implementations that split rects is defined; the `CULL_MODE_NONE` rationale notes that rectangle primitives ignore the cull mode. |
| 0.91 | December 2026 | WARP's first implementation uses the two-triangle emulation and reports `RectListRasterizedAsSinglePrimitive = FALSE`; single-primitive rasterization in WARP is a later step. |
