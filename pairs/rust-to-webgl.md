# CrossTL translation matrix: Rust to WebGL

Measured on commit [`f9acdf8`](https://github.com/ShashankS1011/crosstl/commit/f9acdf806ea70db619f2cc1e96fb7c0a27443e33) at 2026-12-26T09:10:38Z by the [Coverage workflow](https://github.com/ShashankS1011/crosstl/actions/workflows/coverage.yml). CrossTL translated each native Rust probe whose feature WebGL has too straight to WebGL, and glslangValidator checked the result. It is compile-only. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 85.7 %: 12 supported, 1 refused, 1 wrong, 4 untested.

## Gaps

<details>
<summary>2 gaps: 1 refused, 1 wrong</summary>

Wrong, by cause:

- `the translation loses BuiltIn.InstanceIndex`: `instance-index`

Refused, by diagnostic:

- `project.translate.webgl-lowering-unsupported: WebGLLoweringRefused: WebGL cannot lower N construct: call to 'discard', which is neither a GLSL built-in function nor a function the program declares (target webgl) [project.translate.webgl-lowering-unsupported]`: `discard`

</details>

<details>
<summary>4 untested: function 4</summary>

- `the rust probe reads and writes storage buffers, and GLSL ES 3.00 has no storage buffers: its storage qualifiers have no buffer (section 4.3); no uniform-shaped rust probe yet` (4): `Derivative::dfdx`, `Derivative::dfdy`, `Derivative::fwidth`, `SampledImage::sample`

</details>
