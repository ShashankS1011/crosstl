# CrossTL translation matrix: Slang to HIP

Measured on commit [`f9acdf8`](https://github.com/ShashankS1011/crosstl/commit/f9acdf806ea70db619f2cc1e96fb7c0a27443e33) at 2026-12-26T09:10:38Z by the [Coverage workflow](https://github.com/ShashankS1011/crosstl/actions/workflows/coverage.yml). CrossTL translated each native Slang probe whose feature HIP has too straight to HIP, and hipcc checked the result. It is compile-only. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 98.5 %: 266 supported, 3 refused, 1 wrong, 0 untested.

## Gaps

<details>
<summary>4 gaps: 3 refused, 1 wrong</summary>

Wrong, by cause:

- `no template named 'Buffer'`: `texel-buffer`

Refused, by diagnostic:

- `project.translate.slang-import-unsupported: SlangImportRefused: CrossGL cannot represent N Slang construct: Slang InterlockedCompareStoreFloatBitwise needs a float location (target cgl) [project.translate.slang-import-unsupported]`: `InterlockedCompareStoreFloatBitwise`
- `project.translate.slang-import-unsupported: SlangImportRefused: CrossGL cannot represent N Slang construct: Slang InterlockedCompareExchangeFloatBitwise takes N arguments, not N (target cgl) [project.translate.slang-import-unsupported]`: `InterlockedCompareExchangeFloatBitwise`
- `project.translate.workgroup-uniform-load-unsupported: WorkgroupUniformLoadError: workgroupUniformLoad: '<probe>' is not a shared variable declared at program or stage scope for hip (target hip) [project.translate.workgroup-uniform-load-unsupported]`: `workgroupUniformLoad`

</details>
