# CrossTL translation matrix: WGSL to Slang

Measured on commit [`f9acdf8`](https://github.com/ShashankS1011/crosstl/commit/f9acdf806ea70db619f2cc1e96fb7c0a27443e33) at 2026-12-26T09:10:38Z by the [Coverage workflow](https://github.com/ShashankS1011/crosstl/actions/workflows/coverage.yml). CrossTL translated each native WGSL probe whose feature Slang has too straight to Slang, and slangc checked the result. Its compute probes also ran on a runtime. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 97.3 %: 363 supported, 5 refused, 5 wrong, 1 untested.

## Gaps

<details>
<summary>10 gaps: 5 refused, 5 wrong</summary>

Wrong, by cause:

- `error[E30011]: left of '=' is not an l-value` (2): `global-array`, `global-variable`
- `error[E30019]: type mismatch in expression: expected an expression of type 'float[N]', got 'float[N]'` (2): `array-of-arrays`, `shared-2d-array`
- `the translation loses Decoration.DescriptorSet`: `descriptor-set`

Refused, by diagnostic:

- `project.translate.slang-lowering-unsupported: SlangLoweringRefused: Slang cannot lower N construct: Slang has no system value for the built-in @<feature>; it would become a user varying, not the built-in (target slang) [project.translate.slang-lowering-unsupported]` (4): `num-subgroups`, `num-subgroups-in-helper`, `subgroup-id`, `subgroup-id-in-helper`
- `project.translate.slang-lowering-unsupported: SlangLoweringRefused: Slang cannot lower N construct: call to atomicCompareExchangeWeak: atomicCompareExchangeWeak is a built-in function of another language, and Slang declares no function of that name (target slang) [project.translate.slang-lowering-unsupported]`: `atomic-compare-exchange`

</details>

<details>
<summary>1 untested: function 1</summary>

- `untested in the wgsl input row: the probe itself is rejected: error: no definition in scope for identifier: 'subgroupElect'`: `subgroupElect`

</details>
