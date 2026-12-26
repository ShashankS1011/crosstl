# CrossTL translation matrix: OpenCL C to Slang

Measured on commit [`f9acdf8`](https://github.com/ShashankS1011/crosstl/commit/f9acdf806ea70db619f2cc1e96fb7c0a27443e33) at 2026-12-26T09:10:38Z by the [Coverage workflow](https://github.com/ShashankS1011/crosstl/actions/workflows/coverage.yml). CrossTL translated each native OpenCL C probe whose feature Slang has too straight to Slang, and slangc checked the result. The compute probes of its language constructs also ran on a runtime, compared with Slang's own. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 95.1 %: 255 supported, 10 refused, 3 wrong, 0 untested.

## Gaps

<details>
<summary>13 gaps: 10 refused, 3 wrong</summary>

Wrong, by cause:

- `on vulkan-lavapipe as SPIR-V from slangc, the translation computes different results from the native probe` (3): `aggregate-inout-parameter`, `uniform-metal-vector`, `vector-conversion`

Refused, by diagnostic:

- `project.translate.slang-fixed-sampler-state-unsupported: FixedSamplerStateUnsupportedError: fixed sampler state sampler(...) cannot be expressed for slang: slang has no shader-declared sampler state (target slang) [project.translate.slang-fixed-sampler-state-unsupported]` (8): `sampled-texture`, `shared-sampler`, `texture-1d`, `texture-1d-array`, `texture-2d-array`, `texture-3d`, `texture-argument`, `texture-in-helper`
- `project.translate.opencl-printf-value-unsupported: OpenCLPrintfValueUnsupportedError: OpenCL C printf returns an int (N, or -N on failure), and CrossGL printf, the Vulkan debug print, returns nothing, so its result cannot be read [project.translate.opencl-printf-value-unsupported]`: `printf`
- `project.translate.opencl-image-read-unsupported: OpenCLImageReadUnsupportedError: read_imagef on tex: image1d_buffer_t has no CrossGL read (a depth image read returns one float, and a buffer image is not a texture) [project.translate.opencl-image-read-unsupported]`: `texel-buffer`

</details>
