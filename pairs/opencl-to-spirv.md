# CrossTL translation matrix: OpenCL C to SPIR-V

Measured on commit [`f9acdf8`](https://github.com/ShashankS1011/crosstl/commit/f9acdf806ea70db619f2cc1e96fb7c0a27443e33) at 2026-12-26T09:10:38Z by the [Coverage workflow](https://github.com/ShashankS1011/crosstl/actions/workflows/coverage.yml). CrossTL translated each native OpenCL C probe whose feature SPIR-V has too straight to SPIR-V, and spirv-val checked the result. The compute probes of its language constructs also ran on a runtime, compared with SPIR-V's own. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 95.4 %: 251 supported, 10 refused, 2 wrong, 0 untested.

## Gaps

<details>
<summary>12 gaps: 10 refused, 2 wrong</summary>

Wrong, by cause:

- `on vulkan-lavapipe, the translation computes different results from the native probe` (2): `uniform-metal-vector`, `vector-conversion`

Refused, by diagnostic:

- `project.translate.opencl-image-read-unsupported: OpenCLImageReadUnsupportedError: read_imagef on tex: image1d_buffer_t has no CrossGL read (a depth image read returns one float, and a buffer image is not a texture) [project.translate.opencl-image-read-unsupported]`: `texel-buffer`
- `project.translate.vulkan-lowering-unsupported: SpirvLoweringRefused: SPIR-V cannot lower N construct: function call 'absorb' requires a storage buffer argument for parameter q (target vulkan) [project.translate.vulkan-lowering-unsupported]`: `aggregate-inout-parameter`
- `project.translate.vulkan-lowering-unsupported: SpirvLoweringRefused: SPIR-V cannot lower N construct: function call 'bump' requires a storage buffer argument for parameter a (target vulkan) [project.translate.vulkan-lowering-unsupported]`: `inout-parameter`
- `project.translate.vulkan-lowering-unsupported: SpirvLoweringRefused: SPIR-V cannot lower N construct: function call 'outer' requires a storage buffer argument for parameter r (target vulkan) [project.translate.vulkan-lowering-unsupported]`: `out-parameter-forwarding`
- `project.translate.vulkan-lowering-unsupported: SpirvLoweringRefused: SPIR-V cannot lower N construct: function call 'split' requires a storage buffer argument for parameter a (target vulkan) [project.translate.vulkan-lowering-unsupported]`: `out-parameter`
- `project.translate.vulkan-lowering-unsupported: SpirvLoweringRefused: SPIR-V cannot lower N constructs: function call 'advance' requires a storage buffer argument for parameter k; function call 'advance' requires a storage buffer argument for parameter k; function call 'advance' requires a storage buffer argument for parameter k (target vulkan) [project.translate.vulk`: `loop-condition-call`
- `project.translate.vulkan-lowering-unsupported: SpirvLoweringRefused: SPIR-V cannot lower N constructs: function call 'bump' requires a storage buffer argument for parameter k; function call 'leap' requires a storage buffer argument for parameter k; function call 'leap' requires a storage buffer argument for parameter k (target vulkan) [project.translate.vulkan-loweri`: `conditional-side-effect`
- `project.translate.vulkan-lowering-unsupported: SpirvLoweringRefused: SPIR-V cannot lower N constructs: function call 'grow' requires a storage buffer argument for parameter a; function call 'grow' requires a storage buffer argument for parameter a; function call 'copy2' requires a storage buffer argument for parameter a (target vulkan) [project.translate.vulkan-lower`: `inout-argument-lvalues`
- `project.translate.vulkan-lowering-unsupported: SpirvLoweringRefused: SPIR-V cannot lower N constructs: function call 'limit' requires a storage buffer argument for parameter x; function call 'limit' requires a storage buffer argument for parameter x (target vulkan) [project.translate.vulkan-lowering-unsupported]`: `void-return`
- `project.translate.vulkan-lowering-unsupported: SpirvLoweringRefused: SPIR-V cannot lower N constructs: function call 'slot' requires a storage buffer argument for parameter k; function call 'slot' requires a storage buffer argument for parameter k (target vulkan) [project.translate.vulkan-lowering-unsupported]`: `indexed-compound-assignment`

</details>
