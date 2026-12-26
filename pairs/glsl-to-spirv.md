# CrossTL translation matrix: GLSL to SPIR-V

Measured on commit [`f9acdf8`](https://github.com/ShashankS1011/crosstl/commit/f9acdf806ea70db619f2cc1e96fb7c0a27443e33) at 2026-12-26T09:10:38Z by the [Coverage workflow](https://github.com/ShashankS1011/crosstl/actions/workflows/coverage.yml). CrossTL translated each native GLSL probe whose feature SPIR-V has too straight to SPIR-V, and spirv-val checked the result. Its compute probes also ran on a runtime. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 99.8 %: 540 supported, 0 refused, 1 wrong, 0 untested.

## Gaps

<details>
<summary>1 gaps: 0 refused, 1 wrong</summary>

Wrong, by cause:

- `on vulkan-lavapipe as SPIR-V from glslangValidator, the translation computes different results from the native probe`: `textureGatherOffsets`

</details>
