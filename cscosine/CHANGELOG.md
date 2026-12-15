# Changelog of the cscosine fork of OpenCV

## v5.1.0-cuda.4

- CUDA setup: csCMake's `src` layout (`<workspace>/src/opencv`, csCMake and opencv_contrib beside it), for csopencvcuda
  on csorchestrator 1.0.
- CUDA's folder is said on Linux too (`/usr/local/cuda-13.3`): another `nvcc` in the `PATH` is not taken.
- OpenCV's own `FindCUDA` is used with every CMake (`OPENCV_CUDA_FORCE_BUILTIN_CMAKE_MODULE`): the one of CMake 3.x
  forgets `CUDA_CUDA_LIBRARY`, and a machine without an NVIDIA driver (a GitHub runner) has no other `libcuda`.
- Windows: cuDNN 9.24.0 for CUDA 13, as on Linux (before, 9.23.2 for CUDA 12); the packages of MinGW, MSYS2, Strawberry
  Perl and Git are ignored (`CMAKE_IGNORE_PREFIX_PATH`), and no assembler is looked for (`CMAKE_ASM_COMPILER`).
- `FindCUDA` is installed with OpenCV's CMake package, which uses it: a consumer needs no copy of its own (CMake has
  none since policy CMP0146).

## v5.1.0-cpu.5 and v5.1.0-cuda.2

- No source change: the same trees as `v5.1.0-cpu.4` and `v5.1.0-cuda.1`, built by csopencvcpu and csopencvcuda on
  csCMake 1.2.0 and third_party_base_libs 0.1.2 (a release of the distribution needs a new fork tag).

## v5.1.0-cpu.4

- No source change: the same tree as `v5.1.0-cpu.3`, built by csopencvcpu on third_party_base_libs 0.1.1 (a release
  of the distribution needs a new fork tag).

## v5.1.0-cpu.3 and v5.1.0-cuda.1

- `v5.1.0-cuda.1`: built and released by csopencvcuda `v5.1.0-cuda.1` on third_party_base_libs 0.1.1.
- ASM: assemble with the build's C compiler (root `CMakeLists.txt`). With CMake < 4, `check_language(ASM)` picked
  GCC's `cc` in a clang build, which failed on the clang-only `-Wcast-function-type-strict` on the MLAS kernels.

## v5.1.0-cpu.2 (never released: the same fix in `3rdparty/mlas`, too late: the root `CMakeLists.txt` probes first)

## v5.1.0-cpu.1 (never released: the Linux clang builds failed)

- Rebased on upstream `5.1.0`. KleidiCV 26.09 dropped: upstream has it (opencv/opencv#30128).
- Branches renamed to the final layout: `main` (common), `cpu`, `cuda`; opencv_contrib follows the same layout and
  tags.

## v5.0.0-cpu.1

- One common stack on upstream `5.0.0` and one setup commit per variant.
- CPU: the same build as `v5.0.2-cpu.2` (built and released by csopencvcpu `v5.0.1-rc5`), tagged on the new layout.

## Before (history)

`v5.0.1-cpu`, `v5.0.1-cuda`, `v5.0.2-cpu`, `v5.0.2-cpu.1`, `v5.0.2-cpu.2`, `v5.0.2-cuda`: two separate branches on
upstream 5.0.0.
