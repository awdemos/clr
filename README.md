# AMD CLR - Compute Language Runtimes

AMD CLR (Compute Language Runtime) is the part of the HIP runtime that holds the source for AMD's compute-language runtimes: `HIP`, `OpenCL™`, and the shared compute runtime underneath them.

This repository is a fork of the upstream AMD CLR sources. The build steps below assume you have this repository checked out; the repository root is the CLR project itself.

## What is in here

- `hipamd` - the `HIP` language implementation for AMD hardware.
- `opencl` - the [OpenCL™](https://www.khronos.org/opencl/) implementation for AMD hardware.
- `rocclr` - the compute runtime shared by `HIP` and `OpenCL™`.

## How to build and install

### Prerequisites

Building CLR requires the ROCm stack to be installed on the system. See the Quick Start Guide in the [ROCm Docs](https://rocm.docs.amd.com/projects/install-on-linux/en/latest/tutorial/quick-start.html) for the supported ROCm releases and installation steps.

In addition, on Linux you need:

```bash
sudo apt install rocm-llvm-dev
pip3 install CppHeaderParser
```

For OpenCL, install the ICD loader package from your distribution. ICD stands for Installable Client Driver, the mechanism that lets several OpenCL implementations coexist on one machine:

```bash
sudo apt-get install ocl-icd-opencl-dev
```

You also need a C++ compiler, CMake, and git. For the compiler versions that a given ROCm release is tested with, follow the ROCm build documentation rather than a version pinned here.

### Linux

1. Clone this repository and enter it:

   ```bash
   git clone <your checkout of clr>
   cd clr
   ```

   If you build from the upstream `rocm-systems` monorepo instead, the source directory is `rocm-systems/projects/clr` rather than the repository root. Everything after the `cd` step is the same in both layouts.

2. Build **HIP**:

   ```bash
   export CLR_DIR="$(readlink -f .)"
   export HIP_DIR="$(readlink -f /path/to/hip)"

   cd "$CLR_DIR"
   mkdir -p build; cd build
   cmake -DHIP_COMMON_DIR=$HIP_DIR -DCMAKE_PREFIX_PATH="/opt/rocm/" -DCMAKE_INSTALL_PREFIX=$PWD/install -DCLR_BUILD_HIP=ON -DCLR_BUILD_OCL=OFF -DHIP_PLATFORM=amd ..
   make -j$(nproc)
   make install
   ```

   `HIP_COMMON_DIR` points at the HIP sources, which are a separate project from CLR.

3. Build **OpenCL™**:

   ```bash
   cd "$CLR_DIR"
   mkdir -p build; cd build
   cmake -DCMAKE_PREFIX_PATH="/opt/rocm/" -DCLR_BUILD_HIP=OFF -DCLR_BUILD_OCL=ON -DCMAKE_INSTALL_PREFIX=$PWD/install ..
   make -j$(nproc)
   make install
   ```

   To build both in one tree, configure with `-DCLR_BUILD_HIP=ON -DCLR_BUILD_OCL=ON`.

For detailed instructions, see [How to build HIP](https://rocm.docs.amd.com/projects/HIP/en/latest/install/build.html).

### Windows

1. Install the prerequisites:
   - **Visual Studio C++** with the toolset required by your ROCm release. Check the ROCm build documentation for the supported toolsets.
   - **Python 3** - `winget install -e --id Python.Python.3.12`
   - **CMake** - `winget install -e --id Kitware.CMake`

2. Set up environment variables:

   ```cmd
   set HIP_COMMON_DIR=c:\github\hip
   set HIPCC_BIN_DIR=c:\opt\rocm\bin
   ```

   - `HIP_COMMON_DIR` - path to the [HIP](https://github.com/ROCm/rocm-systems/tree/develop/projects/hip) sources.
   - `HIPCC_BIN_DIR` - path to the directory holding `hipcc`, the HIP compiler driver. With TheRock installed, this is `<TheRock install>/rocm/bin`. TheRock is AMD's build and release distribution for ROCm.

   For parallel builds, also set:

   ```cmd
   set CMAKE_BUILD_PARALLEL_LEVEL=<num_parallel_builds>
   ```

   This controls how many compilations run at once for a single project under MSVC.

3. Create a build directory next to the CLR checkout:

   ```cmd
   mkdir clr-build
   cd clr-build
   ```

4. Configure and build. Replace `<path to clr>` with the directory you cloned.

   **Public release build (ROCR and PAL as static libraries):**

   ```cmd
   cmake <path to clr> -DCMAKE_BUILD_TYPE=Release -DCLR_BUILD_HIP=ON -DHIP_COMMON_DIR=%HIP_COMMON_DIR% -DHIPCC_BIN_DIR=%HIPCC_BIN_DIR% -DCMAKE_INSTALL_PREFIX=..\install -D__HIP_ENABLE_PCH=OFF -DROCCLR_ENABLE_HSA=ON -DROCCLR_ENABLE_PAL=ON -D__HIP_ENABLE_RTC=ON -DUSE_PROF_API=OFF -DROCR_DLL_LOAD=OFF
   cmake --build . --config Release -j 6 --target install
   ```

   **Release build (ROCR backend only):**

   ```cmd
   cmake <path to clr> -DCMAKE_BUILD_TYPE=Release -DCLR_BUILD_HIP=ON -DHIP_COMMON_DIR=%HIP_COMMON_DIR% -DHIPCC_BIN_DIR=%HIPCC_BIN_DIR% -DCMAKE_INSTALL_PREFIX=..\install -D__HIP_ENABLE_PCH=OFF -DROCCLR_ENABLE_HSA=ON -DROCCLR_ENABLE_PAL=OFF -D__HIP_ENABLE_RTC=ON -DUSE_PROF_API=OFF -DROCR_DLL_LOAD=OFF
   cmake --build . --config Release -j 6 --target install
   ```

   What the non-obvious switches do:
   - `-D__HIP_ENABLE_PCH=OFF` - disable precompiled headers.
   - `-DROCCLR_ENABLE_HSA=ON` - build the HSA (Heterogeneous System Architecture) code object path in rocclr.
   - `-DROCCLR_ENABLE_PAL=ON|OFF` - build against PAL, the AMD Platform Abstraction Layer, or use the ROCR user-mode interface instead.
   - `-D__HIP_ENABLE_RTC=ON` - enable run-time compilation of HIP kernels.
   - `-DUSE_PROF_API=OFF` - build without the profiling API.
   - `-DROCR_DLL_LOAD=OFF` - link ROCR statically rather than loading it from a DLL.

## Tests

### HIP

`hip-tests` is a separate project hosted at [hip-tests](https://github.com/ROCm/rocm-systems/tree/develop/projects/hip-tests). Refer to that repository for build and run instructions.

### OpenCL™

`ocltst` can be generated from this tree:

```bash
cmake -DCMAKE_PREFIX_PATH="$PWD/opencl/amdocl;/opt/rocm/" -DCLR_BUILD_HIP=OFF -DCLR_BUILD_OCL=ON -DBUILD_TESTS=ON ..
```

The `ocltst` binaries are built under `$CLR_DIR/build/tests/ocltst`.

[OpenCL-CTS](https://github.com/rocm/opencl-cts), the Khronos Conformance Test Suite, can also be used to validate OpenCL functionality.

## Release Notes

Release notes are published in the [CLR change log](./CHANGELOG.md).

## Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md) for contribution guidelines and [CODEOWNERS](./CODEOWNERS) for who reviews what. A clang-format check is available as a pre-commit hook under [.github/hooks](./.github/hooks); install it with `.github/hooks/pre-commit` copied into your `.git/hooks` directory. Formatting rules live in [.clang-format](./.clang-format).

## License

See [LICENSE.md](./LICENSE.md).

## Disclaimer

The information presented in this document is for informational purposes only and may contain technical inaccuracies, omissions, and typographical errors. The information contained herein is subject to change and may be rendered inaccurate for many reasons, including but not limited to product and roadmap changes, component and motherboard version changes, new model and/or product releases, product differences between differing manufacturers, software changes, BIOS flashes, firmware upgrades, or the like. Any computer system has risks of security vulnerabilities that cannot be completely prevented or mitigated.

AMD assumes no obligation to update or otherwise correct or revise this information. However, AMD reserves the right to revise this information and to make changes from time to time to the content hereof without obligation of AMD to notify any person of such revisions or changes.

THIS INFORMATION IS PROVIDED "AS IS." AMD MAKES NO REPRESENTATIONS OR WARRANTIES WITH RESPECT TO THE CONTENTS HEREOF AND ASSUMES NO RESPONSIBILITY FOR ANY INACCURACIES, ERRORS, OR OMISSIONS THAT MAY APPEAR IN THIS INFORMATION. AMD SPECIFICALLY DISCLAIMS ANY IMPLIED WARRANTIES OF NON-INFRINGEMENT, MERCHANTABILITY, OR FITNESS FOR ANY PARTICULAR PURPOSE. IN NO EVENT WILL AMD BE LIABLE TO ANY PERSON FOR ANY RELIANCE, DIRECT, INDIRECT, SPECIAL, OR OTHER CONSEQUENTIAL DAMAGES ARISING FROM THE USE OF ANY INFORMATION CONTAINED HEREIN, EVEN IF AMD IS EXPRESSLY ADVISED OF THE POSSIBILITY OF SUCH DAMAGES.

AMD, the AMD Arrow logo, and combinations thereof are trademarks of Advanced Micro Devices, Inc. Other product names used in this publication are for identification purposes only and may be trademarks of their respective companies.

© 2025 Advanced Micro Devices, Inc. All Rights Reserved.

OpenCL™ is a registered trademark of Apple Inc.
