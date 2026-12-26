# CrossTL translation matrix: OpenCL C to Mojo

Measured on commit [`f9acdf8`](https://github.com/ShashankS1011/crosstl/commit/f9acdf806ea70db619f2cc1e96fb7c0a27443e33) at 2026-12-26T09:10:38Z by the [Coverage workflow](https://github.com/ShashankS1011/crosstl/actions/workflows/coverage.yml). CrossTL translated each native OpenCL C probe whose feature Mojo has too straight to Mojo, and mojo checked the result. It is compile-only. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 92.2 %: 213 supported, 16 refused, 2 wrong, 0 untested.

## Gaps

<details>
<summary>18 gaps: 16 refused, 2 wrong</summary>

Wrong, by cause:

- `use of unknown declaration 'ptr'` (2): `buffer-in-helper`, `shared-memory-in-helper`

Refused, by diagnostic:

- `project.translate.mojo-refused: MojoRefusal: Mojo dereference: operand of type ptr<f32> is not a pointer, and Mojo dereferences only a pointer, with p[]` (7): `buffer-element-argument`, `inout-argument-lvalues`, `inout-parameter`, `out-parameter-forwarding`, `pointer-arithmetic`, `pointer-local`, `void-return`
- `project.translate.mojo-refused: MojoRefusal: Mojo dereference: operand of type ptr<i32> is not a pointer, and Mojo dereferences only a pointer, with p[]` (3): `conditional-side-effect`, `indexed-compound-assignment`, `loop-condition-call`
- `project.translate.mojo-lowering-unsupported: MojoLoweringRefused: Mojo cannot lower N construct: function: call to '<feature>', a built-in function of another shading language that Mojo does not define and the program does not declare (target mojo) [project.translate.mojo-lowering-unsupported]` (2): `atomic_load`, `atomic_store`
- `project.translate.mojo-refused: MojoRefusal: Mojo dereference: operand of type ptr<Pair> is not a pointer, and Mojo dereferences only a pointer, with p[]`: `aggregate-inout-parameter`
- `project.translate.mojo-refused: MojoRefusal: Unsupported atomicAdd for Mojo codegen; scalar integer target required: i32`: `atomic-add`
- `project.translate.mojo-refused: MojoRefusal: Unsupported atomicCompareExchange for Mojo codegen; scalar integer target required: i32`: `atomic-compare-exchange`
- `project.translate.mojo-refused: MojoRefusal: Unsupported atomicMax for Mojo codegen; scalar integer target required: i32`: `atomic-min-max`

</details>
