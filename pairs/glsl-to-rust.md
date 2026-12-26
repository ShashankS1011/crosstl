# CrossTL translation matrix: GLSL to Rust

Measured on commit [`f9acdf8`](https://github.com/ShashankS1011/crosstl/commit/f9acdf806ea70db619f2cc1e96fb7c0a27443e33) at 2026-12-26T09:10:38Z by the [Coverage workflow](https://github.com/ShashankS1011/crosstl/actions/workflows/coverage.yml). CrossTL translated each native GLSL probe whose feature Rust has too straight to Rust, and rust-gpu checked the result. Its compute probes also ran on a runtime. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 93.4 %: 438 supported, 29 refused, 2 wrong, 0 untested.

## Gaps

<details>
<summary>31 gaps: 29 refused, 2 wrong</summary>

Wrong, by cause:

- `Capability StorageImageMultisample is required when using multisampled storage image`: `imageSamples`
- `[VUID-StandaloneSpirv-OpEntryPoint-N] Entry-point has conflicting output location assignment at location N, component N`: `multiple-render-targets`

Refused, by diagnostic:

- `project.translate.rust-refused: RustRefusal: Rust mesh stage requires outputtopology attribute` (10): `mesh-cull-primitive`, `mesh-layer`, `mesh-local-invocation-index`, `mesh-output-lines`, `mesh-output-points`, `mesh-per-primitive-output`, `mesh-primitive-id`, `mesh-task-payload`, `mesh-viewport-index`, `mesh-workgroup-id`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: global: 'payload' is written, and rust-gpu has no mutable statics (target rust) [project.translate.rust-lowering-unsupported]` (5): `any-hit`, `closest-hit`, `miss`, `ray-custom-attributes`, `ray-shader-record`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: texture operation: '<feature>' reads with a texel offset, and spirv-std's image operands have no Offset (target rust) [project.translate.rust-lowering-unsupported]` (3): `textureGradOffset`, `textureLodOffset`, `textureOffset`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: built-in: 'gl_HelperInvocation' is used by name, and the rust-gpu output binds no entry-point parameter for it (target rust) [project.translate.rust-lowering-unsupported]`: `helper-invocation`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'float16_t' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `half`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'fwidth_coarse' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `fwidthCoarse`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'fwidth_fine' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `fwidthFine`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: global: 'attributes' is written, and rust-gpu has no mutable statics (target rust) [project.translate.rust-lowering-unsupported]`: `ray-reported-attributes`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: global: 'data' is written, and rust-gpu has no mutable statics (target rust) [project.translate.rust-lowering-unsupported]`: `callable`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: function: 'equal' has no rust-gpu lowering for these operands; function: 'notEqual' has no rust-gpu lowering for these operands; function: 'any' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `bool-vector-logic`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: ray tracing: ray_generation entry point '<probe>': 'CallShader' hands on a value that is not a variable; global: 'data' is written, and rust-gpu has no mutable statics; ray tracing: 'CallShader' hands on '?', which is not a ray tracing entry parameter of the function (ta`: `ray-callable-data`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: ray tracing: ray_generation entry point '<probe>': 'TraceRay' hands on a value that is not a variable; global: 'payload' is written, and rust-gpu has no mutable statics; ray tracing: 'TraceRay' with N arguments has no rust-gpu lowering (target rust) [project.translate.r`: `ray-payload`
- `project.translate.rust-refused: RustRefusal: Rust mesh stage requires outputtopology attribute`: `mesh`
- `project.translate.rust-refused: RustRefusal: type: glam has no 2x3 matrix of f32 (Mat2x3<f32>); rust-gpu shaders have square f32 and f64 matrices`: `matrix-resize`

</details>
