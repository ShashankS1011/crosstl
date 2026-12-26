# CrossTL translation matrix: HLSL to Rust

Measured on commit [`f9acdf8`](https://github.com/ShashankS1011/crosstl/commit/f9acdf806ea70db619f2cc1e96fb7c0a27443e33) at 2026-12-26T09:10:38Z by the [Coverage workflow](https://github.com/ShashankS1011/crosstl/actions/workflows/coverage.yml). CrossTL translated each native HLSL probe whose feature Rust has too straight to Rust, and rust-gpu checked the result. Its compute probes also ran on a runtime. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 90.9 %: 512 supported, 44 refused, 7 wrong, 0 untested.

## Gaps

<details>
<summary>51 gaps: 44 refused, 7 wrong</summary>

Wrong, by cause:

- `error[E0277]: the trait bound 'spirv_std::glam::Vec3: ImageCoordinate<f32, 1, 0>' is not satisfied` (2): `Texture2DArray.CalculateLevelOfDetail`, `Texture2DArray.CalculateLevelOfDetailUnclamped`
- `error[E0277]: the trait bound 'spirv_std::glam::Vec4: ImageCoordinate<f32, 3, 0>' is not satisfied` (2): `TextureCUBEArray.CalculateLevelOfDetail`, `TextureCUBEArray.CalculateLevelOfDetailUnclamped`
- `Before SPIR-V N.N, Index must be a constant instruction`: `QuadReadLaneAt`
- `[VUID-StandaloneSpirv-OpEntryPoint-N] Entry-point has conflicting output location assignment at location N, component N`: `multiple-render-targets`
- `error[E0425]: cannot find type 'BuiltInTriangleIntersectionAttributes' in this scope`: `ReportHit`

Refused, by diagnostic:

- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: stage: a geometry stage names one input primitive (layout(points|lines|... ) in), one output primitive and max_vertices (layout(points|line_strip|triangle_strip, max_vertices = N) out); stage: geometry entry point '<probe>' takes parameters or returns a value; rust-gpu o` (9): `Stream.Append`, `Stream.RestartStrip`, `geometry-input-lines`, `geometry-input-lines-adjacency`, `geometry-input-triangles`, `geometry-input-triangles-adjacency`, `geometry-invocations`, `geometry-output-line-strip`, `geometry-output-triangle-strip`
- `project.translate.rust-texture-operand-unsupported: TextureOperandUnsupportedError: 'textureCompare' is a depth comparison with a level-of-detail bias, which rust output cannot carry: the rust generator does not lower it (target rust) [project.translate.rust-texture-operand-unsupported]` (6): `Texture1D.SampleCmpBias`, `Texture1DArray.SampleCmpBias`, `Texture2D.SampleCmpBias`, `Texture2DArray.SampleCmpBias`, `TextureCUBE.SampleCmpBias`, `TextureCUBEArray.SampleCmpBias`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'DispatchMesh' hands on a payload that is not the task payload variable (target rust) [project.translate.rust-lowering-unsupported]` (3): `task-local-invocation-index`, `task-payload-array`, `task-workgroup-id`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: type imageBuffer<...>: built-in type template with no Rust spelling (target rust) [project.translate.rust-lowering-unsupported]` (3): `RWBuffer.GetDimensions`, `RWBuffer.Load`, `storage-texel-buffer`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: atomic: atomicCompSwap on a f32 location has no spirv_std atomic (target rust) [project.translate.rust-lowering-unsupported]` (2): `InterlockedCompareExchangeFloatBitwise`, `InterlockedCompareStoreFloatBitwise`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: '<feature>' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]` (2): `f16tof32`, `f32tof16`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: texture operation: 'textureQueryLod' has no rust-gpu lowering for these operands on a Image!(1D, type=f32, sampled, arrayed) image (target rust) [project.translate.rust-lowering-unsupported]` (2): `Texture1DArray.CalculateLevelOfDetail`, `Texture1DArray.CalculateLevelOfDetailUnclamped`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: function: 'f16vec2' has no rust-gpu lowering for these operands; function: '<feature>' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]` (2): `asfloat16`, `dot2add`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: built-in: 'gl_HelperInvocation' is used by name, and the rust-gpu output binds no entry-point parameter for it (target rust) [project.translate.rust-lowering-unsupported]`: `helper-invocation`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'DispatchMesh' hands on a payload that is not the task payload variable (target rust) [project.translate.rust-lowering-unsupported]`: `DispatchMesh`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'DispatchMesh' hands on a payload that is not the task payload variable (target rust) [project.translate.rust-lowering-unsupported]`: `task`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'buffer_dimensions' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `runtime-array-length`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'buffer_increment_counter' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `RWStructuredBuffer.IncrementCounter`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'float16' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `half`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: ray query: 'CandidateObjectToWorld4x3' returns a 4x3 or 3x4 matrix, and glam has no non-square matrix type (target rust) [project.translate.rust-lowering-unsupported]`: `RayQuery.CandidateObjectToWorld4x3`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: ray query: 'CommittedObjectToWorld4x3' returns a 4x3 or 3x4 matrix, and glam has no non-square matrix type (target rust) [project.translate.rust-lowering-unsupported]`: `RayQuery.CommittedObjectToWorld4x3`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: texture operation: 'imageSize' has no rust-gpu lowering for these operands on a Image!(1D, type=f32, sampled=false, arrayed) image (target rust) [project.translate.rust-lowering-unsupported]`: `RWTexture1DArray.GetDimensions`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: texture operation: 'textureSize' has no rust-gpu lowering for these operands on a Image!(1D, type=f32, sampled, arrayed) image (target rust) [project.translate.rust-lowering-unsupported]`: `Texture1DArray.GetDimensions`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: type ConstantBuffer<...>: built-in type template with no Rust spelling (target rust) [project.translate.rust-lowering-unsupported]`: `push-constant`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: ray tracing: ray_closest_hit entry point '<probe>': 'CallShader' hands on 'payload', which is the incoming_ray_payload variable; ray tracing: 'CallShader' takes the shader index as a constant generic parameter of execute_callable, which needs an integer literal (target r`: `CallShader`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: resource: 'obj' (AppendStructuredBuffer<float>) is not lowered to a rust-gpu resource binding; function: 'buffer_append' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `AppendStructuredBuffer.Append`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: stage: a geometry stage names one input primitive (layout(points|lines|... ) in), one output primitive and max_vertices (layout(points|line_strip|triangle_strip, max_vertices = N) out); stage: geometry entry point '<probe>' takes parameters or returns a value; rust-gpu o`: `geometry`
- `project.translate.rust-refused: RustRefusal: type: glam has no 2x3 matrix of f32 (Mat2x3<f32>); rust-gpu shaders have square f32 and f64 matrices`: `matrix-resize`

</details>
