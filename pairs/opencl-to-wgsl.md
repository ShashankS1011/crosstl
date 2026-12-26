# CrossTL translation matrix: OpenCL C to WGSL

Measured on commit [`f9acdf8`](https://github.com/ShashankS1011/crosstl/commit/f9acdf806ea70db619f2cc1e96fb7c0a27443e33) at 2026-12-26T09:10:38Z by the [Coverage workflow](https://github.com/ShashankS1011/crosstl/actions/workflows/coverage.yml). CrossTL translated each native OpenCL C probe whose feature WGSL has too straight to WGSL, and naga checked the result. The compute probes of its language constructs also ran on a runtime, compared with WGSL's own. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 95.0 %: 229 supported, 9 refused, 3 wrong, 0 untested.

## Gaps

<details>
<summary>12 gaps: 9 refused, 3 wrong</summary>

Wrong, by cause:

- `on vulkan-lavapipe as SPIR-V from naga, the translation computes different results from the native probe` (3): `aggregate-inout-parameter`, `uniform-metal-vector`, `vector-conversion`

Refused, by diagnostic:

- `project.translate.wgsl-fixed-sampler-state-unsupported: FixedSamplerStateUnsupportedError: fixed sampler state sampler(...) cannot be expressed for wgsl: wgsl has no shader-declared sampler state (target wgsl) [project.translate.wgsl-fixed-sampler-state-unsupported]` (7): `sampled-texture`, `shared-sampler`, `texture-1d`, `texture-2d-array`, `texture-3d`, `texture-argument`, `texture-in-helper`
- `project.translate.wgsl-foreign-builtin-call: WGSLForeignBuiltinCallError: WGSL target cannot lower the call to <feature>(): <feature> is a built-in function of another language, and WGSL declares no built-in function of that name (target wgsl) [project.translate.wgsl-foreign-builtin-call]` (2): `atomic_load`, `atomic_store`

</details>
