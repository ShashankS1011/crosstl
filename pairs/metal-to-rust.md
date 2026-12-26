# CrossTL translation matrix: Metal to Rust

Measured on commit [`f9acdf8`](https://github.com/ShashankS1011/crosstl/commit/f9acdf806ea70db619f2cc1e96fb7c0a27443e33) at 2026-12-26T09:10:38Z by the [Coverage workflow](https://github.com/ShashankS1011/crosstl/actions/workflows/coverage.yml). CrossTL translated each native Metal probe whose feature Rust has too straight to Rust, and rust-gpu checked the result. The compute probes of its language constructs also ran on a runtime, compared with Rust's own. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 89.1 %: 366 supported, 45 refused, 0 wrong, 2 untested.

## Gaps

<details>
<summary>45 gaps: 45 refused, 0 wrong</summary>

Refused, by diagnostic:

- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'atomicThreadFence' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]` (11): `atomic_exchange`, `atomic_fetch_add`, `atomic_fetch_and`, `atomic_fetch_max`, `atomic_fetch_min`, `atomic_fetch_or`, `atomic_fetch_xor`, `atomic_load`, `atomic_max`, `atomic_min`, `atomic_store`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: stage: mesh entry point '<probe>' names no thread-group size (target rust) [project.translate.rust-lowering-unsupported]` (10): `mesh-cull-primitive`, `mesh-layer`, `mesh-local-invocation-index`, `mesh-output-lines`, `mesh-output-points`, `mesh-per-primitive-output`, `mesh-primitive-id`, `mesh-task-payload`, `mesh-viewport-index`, `mesh-workgroup-id`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: stage: task entry point '<probe>' names no thread-group size; function: 'DispatchMesh' hands on a payload that is not the task payload variable (target rust) [project.translate.rust-lowering-unsupported]` (3): `task-local-invocation-index`, `task-payload-array`, `task-workgroup-id`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'NonUniformResourceIndex' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]` (2): `array-of-textures-loop-index`, `unsized-array-of-textures`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'atomicCompareExchangeWeak' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]` (2): `atomic-compare-exchange`, `atomic_compare_exchange_weak_explicit`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: built-in: 'gl_HelperInvocation' is used by name, and the rust-gpu output binds no entry-point parameter for it (target rust) [project.translate.rust-lowering-unsupported]`: `helper-invocation`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: call to CrossGLMetalVectorIndex_vec2_set passes b to the out/inout parameter N and reads it in argument N; Rust cannot borrow it mutably while it is read (target rust) [project.translate.rust-lowering-unsupported]`: `struct-matrix-member`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: call to CrossGLMetalVectorIndex_vec2_set passes m to the out/inout parameter N and reads it in argument N; Rust cannot borrow it mutably while it is read (target rust) [project.translate.rust-lowering-unsupported]`: `matrix-parameter`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'fabs' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `fabs`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'float16' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `half`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: resource: uniform 'params': 'Params.b' is at std140 offset N, rust-gpu lays it out at offset N (target rust) [project.translate.rust-lowering-unsupported]`: `uniform-cbuffer-vector`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: resource: uniform 'params': 'Params.g' is at std140 offset N, rust-gpu lays it out at offset N (target rust) [project.translate.rust-lowering-unsupported]`: `uniform-metal-vector`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: resource: uniform 'params': 'Params.m column N' is at std140 offset N, rust-gpu lays it out at offset N (target rust) [project.translate.rust-lowering-unsupported]`: `uniform-matrix3`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: stage: mesh entry point '<probe>' names no thread-group size (target rust) [project.translate.rust-lowering-unsupported]`: `mesh`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: function: 'atomicThreadFence' has no rust-gpu lowering for these operands; function: 'atomicCompareExchangeWeak' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `atomic_compare_exchange_weak`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: parameter: 'data' of 'CrossGLMetalVectorIndex_vec2_add_assign_resource_index' points into a storage buffer; the rust-gpu output passes storage buffers only as entry-point slices; function: 'buffer_load' has no rust-gpu lowering for these operands; a vector component o`: `matrix-buffer`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: parameter: 'data' of 'CrossGLMetalVectorIndex_vec2_add_assign_resource_r_index' points into a storage buffer; the rust-gpu output passes storage buffers only as entry-point slices; function: 'buffer_load' has no rust-gpu lowering for these operands; function: 'buffer_`: `buffer-row-major-matrix`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: parameter: 'data' of 'CrossGLMetalVectorIndex_vec2_add_assign_resource_r_index_index' points into a storage buffer; the rust-gpu output passes storage buffers only as entry-point slices; function: 'buffer_load' has no rust-gpu lowering for these operands; function: 'b`: `buffer-row-major-array`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: stage: task entry point '<probe>' names no thread-group size; function: 'DispatchMesh' hands on a payload that is not the task payload variable (target rust) [project.translate.rust-lowering-unsupported]`: `task`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: type: Vec<f32> is a heap vector, which a no_std rust-gpu shader cannot allocate; type: a dynamic array (Vec) needs an allocator, which rust-gpu shaders do not have (target rust) [project.translate.rust-lowering-unsupported]`: `constant-array-size`
- `project.translate.rust-refused: RustRefusal: Unsupported gl_BaseVertex stage parameter semantic for Rust codegen; expected i32 type`: `base-vertex`
- `project.translate.rust-refused: RustRefusal: type: glam has no 2x3 matrix of f32 (Mat2x3<f32>); rust-gpu shaders have square f32 and f64 matrices`: `matrix-resize`

</details>

<details>
<summary>2 untested: function 2</summary>

- `the target's own probe is rejected: error: saturating_add is not implemented yet`: `addsat`
- `the target's own probe is rejected: error: saturating_sub is not implemented yet`: `subsat`

</details>
