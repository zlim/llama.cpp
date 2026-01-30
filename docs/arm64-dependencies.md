# ARM64 Build-Time and Runtime Dependencies for llama.cpp

This document identifies all build-time and runtime libraries and dependencies
for llama.cpp on ARM64 (AArch64) platforms.

---

## 1. Core Build-Time Dependencies (Required)

These are needed for any ARM64 build regardless of backend selection.

| Dependency | Type | Source File | Notes |
|---|---|---|---|
| CMake >= 3.14 | Build tool | `CMakeLists.txt:1` | Build system generator |
| C/C++ Compiler (GCC or Clang) | Build tool | `ggml/src/ggml-cpu/CMakeLists.txt` | Must support `-march=armv8-a` or higher |
| POSIX Threads (`libpthread`) | System library | `ggml/src/CMakeLists.txt` (via `find_package(Threads)`) | Linked as `Threads::Threads` |
| Math library (`libm`) | System library | `ggml/src/CMakeLists.txt` (via `find_library(m)`) | Standard math functions |
| Dynamic linker (`libdl`) | System library | `ggml/src/CMakeLists.txt` | Linux/Android only; for `GGML_BACKEND_DL` dynamic backend loading |

**Typical apt packages (Debian/Ubuntu arm64):**
```
build-essential cmake git
```

---

## 2. Core Runtime Dependencies (Required)

| Dependency | Type | Notes |
|---|---|---|
| `libpthread` | System library | Thread support |
| `libm` | System library | Math functions |
| `libdl` | System library | Dynamic loading (Linux); needed if backends are loaded as shared libraries |
| `libgomp1` | Runtime library | OpenMP runtime; required when built with `GGML_OPENMP=ON` (default) |

---

## 3. CPU Backend — ARM64-Specific Dependencies

The CPU backend (`ggml/src/ggml-cpu/CMakeLists.txt`) is the primary compute path
on ARM64 and has the most architecture-specific configuration.

### 3.1 ARM CPU Feature Flags and Architecture Requirements

The build system detects `aarch64|arm.*|ARM64` via `CMAKE_SYSTEM_PROCESSOR` and
sets `GGML_SYSTEM_ARCH=ARM` (see `ggml/cmake/common.cmake`).

| Feature | Min Architecture | Compiler Flag | CMake Define | Runtime Detection |
|---|---|---|---|---|
| NEON | ARMv8-a (baseline) | `-march=armv8-a` | (always on for aarch64) | Always present |
| DOTPROD | ARMv8.2-a | `+dotprod` | `GGML_USE_DOTPROD` | `HWCAP_ASIMDDP` / `hw.optional.arm.FEAT_DotProd` |
| FP16 Vector Arithmetic | ARMv8.2-a | `+fp16` | `GGML_USE_FP16_VECTOR_ARITHMETIC` | `HWCAP_FPHP` |
| SVE | ARMv8.2-a | `+sve` | `GGML_USE_SVE` | `HWCAP_SVE` |
| I8MM (MATMUL_INT8) | ARMv8.6-a | `+i8mm` | `GGML_USE_MATMUL_INT8` | `HWCAP2_I8MM` / `hw.optional.arm.FEAT_I8MM` |
| SVE2 | ARMv8.6-a | `+sve2` | `GGML_USE_SVE2` | `HWCAP2_SVE2` |
| SME | ARMv9.2-a | `+sme` | `GGML_USE_SME` | `HWCAP2_SME` / `hw.optional.arm.FEAT_SME` |

**Runtime detection source:** `ggml/src/ggml-cpu/arch/arm/cpu-feats.cpp`
- Linux: `getauxval(AT_HWCAP)` and `getauxval(AT_HWCAP2)`
- macOS: `sysctlbyname()`
- SVE vector length: `svcntb()` intrinsic

### 3.2 CPU Backend Variant Builds

When `GGML_CPU_ALL_VARIANTS=ON`, the following ARM64 variant libraries are built
(`ggml/src/ggml-cpu/CMakeLists.txt:385-413`):

**Linux ARM64:**
| Variant | Features |
|---|---|
| `armv8.0_1` | Baseline NEON only |
| `armv8.2_1` | DOTPROD |
| `armv8.2_2` | DOTPROD + FP16 |
| `armv8.2_3` | DOTPROD + FP16 + SVE |
| `armv8.6_1` | DOTPROD + FP16 + SVE + I8MM |
| `armv8.6_2` | DOTPROD + FP16 + SVE + I8MM + SVE2 |
| `armv9.2_1` | DOTPROD + FP16 + SVE + I8MM + SME |
| `armv9.2_2` | DOTPROD + FP16 + SVE + I8MM + SVE2 + SME |

**Apple Silicon:**
| Variant | Features |
|---|---|
| `apple_m1` | DOTPROD |
| `apple_m2_m3` | DOTPROD + I8MM |
| `apple_m4` | DOTPROD + I8MM + SME (no SVE) |

**Android ARM64:**
| Variant | Features |
|---|---|
| `android_armv8.0_1` | Baseline |
| `android_armv8.2_1` | DOTPROD |
| `android_armv8.2_2` | DOTPROD + FP16 |
| `android_armv8.6_1` | DOTPROD + FP16 + SVE + I8MM |
| `android_armv9.0_1` | DOTPROD + FP16 + SVE |
| `android_armv9.2_1` | DOTPROD + FP16 + SVE + I8MM + SME |
| `android_armv9.2_2` | DOTPROD + FP16 + SVE + I8MM + SVE2 + SME |

### 3.3 KleidiAI (Optional ARM Optimization Library)

| Property | Value |
|---|---|
| CMake option | `GGML_CPU_KLEIDIAI=ON` |
| Source | Fetched from `ARM-software/kleidiai` v1.16.0 at build time |
| Purpose | Optimized microkernels for ARM CPU tensor operations |
| Features used | DOTPROD, I8MM, SVE, SME2 |
| Config source | `ggml/src/ggml-cpu/kleidiai/` |

KleidiAI provides NEON dot product kernels, I8MM matrix multiply kernels, SVE
kernels, and SME2 streaming assembly kernels. Kernel selection is based on
runtime CPU feature detection.

### 3.4 OpenMP (Optional Threading Library)

| Property | Value |
|---|---|
| CMake option | `GGML_OPENMP=ON` (default) |
| Build-time | `libomp-dev` or `libgomp-dev` package |
| Runtime | `libgomp1` (GCC) or `libomp5` (Clang/LLVM) |
| Note | Disabled by default for Android (`GGML_OPENMP=OFF`) |

### 3.5 Accelerate Framework (macOS/Apple Silicon Only)

| Property | Value |
|---|---|
| CMake option | `GGML_ACCELERATE=ON` (default on Apple) |
| Framework | `Accelerate.framework` |
| Purpose | Optimized BLAS, vDSP, vImage for Apple Silicon |
| Defines | `GGML_USE_ACCELERATE`, `ACCELERATE_NEW_LAPACK`, `ACCELERATE_LAPACK_ILP64` |

### 3.6 memkind (Optional HBM Support)

| Property | Value |
|---|---|
| CMake option | `GGML_CPU_HBM=ON` |
| Library | `libmemkind` |
| Purpose | High Bandwidth Memory allocation |
| ARM64 relevance | Servers with HBM (e.g., Arm Neoverse with HBM) |

---

## 4. BLAS Backend Dependencies

Source: `ggml/src/ggml-blas/CMakeLists.txt`

| BLAS Vendor | ARM64 Support | Package / Library | Notes |
|---|---|---|---|
| Apple Accelerate | Native (Apple Silicon) | System framework | Default on macOS |
| OpenBLAS | Excellent | `libopenblas-dev` / `libopenblas64-dev` | Recommended for Linux ARM64 |
| BLIS (FLAME) | Yes | `libblis-dev` | pkg-config: `blis` |
| ATLAS | Yes | `libatlas-base-dev` | pkg-config: `blas-atlas` |
| FlexiBLAS | Yes | `libflexiblas-dev` | pkg-config: `flexiblas_api` |
| Intel MKL | No (x86 only) | `libmkl-dev` | Not applicable to ARM64 |
| NVIDIA NVPL | Arm (Grace) | NVIDIA HPC SDK | For NVIDIA Grace ARM CPUs |

CMake option: `GGML_BLAS=ON` with `GGML_BLAS_VENDOR=<vendor>`

---

## 5. GPU/Accelerator Backend Dependencies on ARM64

### 5.1 Metal (Apple Silicon Only)

Source: `ggml/src/ggml-metal/CMakeLists.txt`

| Dependency | Type |
|---|---|
| `Foundation.framework` | Apple system framework |
| `Metal.framework` | Apple GPU framework |
| `MetalKit.framework` | Apple Metal utilities |

CMake option: `GGML_METAL=ON`

### 5.2 Vulkan (Cross-Platform GPU)

Source: `ggml/src/ggml-vulkan/CMakeLists.txt`

| Dependency | Type | Package |
|---|---|---|
| Vulkan SDK | Build + Runtime | `libvulkan-dev` (build), `libvulkan1` (runtime) |
| `glslc` | Build tool | Shader compiler from Vulkan SDK or `glslc` package |
| Vulkan ICD | Runtime | `mesa-vulkan-drivers` or vendor-specific ICD |

CMake option: `GGML_VULKAN=ON`

ARM64 relevance: Works with ARM Mali, Adreno, and other ARM GPUs with Vulkan drivers.

### 5.3 OpenCL (ARM GPU - Qualcomm Adreno)

Source: `ggml/src/ggml-opencl/CMakeLists.txt`

| Dependency | Type | Package |
|---|---|---|
| OpenCL SDK | Build + Runtime | `opencl-headers`, `ocl-icd-opencl-dev` (build); `ocl-icd-libopencl1` (runtime) |
| Python 3 | Build tool | For kernel embedding |
| Adreno GPU driver | Runtime | Qualcomm proprietary |

CMake option: `GGML_OPENCL=ON`
Adreno-specific: `GGML_OPENCL_USE_ADRENO_KERNELS=ON`

### 5.4 CANN (Huawei Ascend NPU)

Source: `ggml/src/ggml-cann/CMakeLists.txt`

| Dependency | Type | Notes |
|---|---|---|
| Ascend Toolkit | Build + Runtime | Set via `ASCEND_TOOLKIT_HOME` env variable |
| `libascendcl` | Runtime library | Ascend compute library |
| `libnnopbase` | Runtime library | Neural network ops |
| `libopapi` | Runtime library | Operations API |
| `libacl_op_compiler` | Runtime library | ACL operator compiler |

CMake option: `GGML_CANN=ON`

Explicitly supports `aarch64` via `CMAKE_SYSTEM_PROCESSOR` check.

### 5.5 Hexagon DSP (Qualcomm Snapdragon)

Source: `ggml/src/ggml-hexagon/CMakeLists.txt`

| Dependency | Type | Notes |
|---|---|---|
| Hexagon SDK | Build | `HEXAGON_SDK_ROOT` env variable; SDK Community Edition 6.4+ |
| Hexagon Tools | Build | `HEXAGON_TOOLS_ROOT` env variable |
| `libdl` | Runtime (Linux) | Dynamic library loader |
| `liblog` | Runtime (Android) | Android logging library |

CMake option: `GGML_HEXAGON=ON`

Supported HTP versions: v68, v69, v73, v75, v79, v81.
ARM64 relevance: Hexagon DSP is a co-processor in Qualcomm Snapdragon ARM64 SoCs.

### 5.6 SYCL (Limited ARM64)

Source: `ggml/src/ggml-sycl/CMakeLists.txt`

| Dependency | Type | Notes |
|---|---|---|
| SYCL Compiler | Build | Intel LLVM/oneAPI or open-source Clang with SYCL |
| oneMath / oneMKL | Build + Runtime | Math library (vendor-specific BLAS) |

CMake option: `GGML_SYCL=ON`

ARM64 relevance: Limited. SYCL can target ARM64 hosts with attached NVIDIA/AMD GPUs,
but Intel oneAPI tooling has limited native ARM64 support.

### 5.7 RPC (Remote Procedure Call)

Source: `ggml/src/ggml-rpc/CMakeLists.txt`

| Dependency | Type | Notes |
|---|---|---|
| `ws2_32` | Runtime (Windows) | Windows socket library |

CMake option: `GGML_RPC=ON`

Architecture-agnostic. No ARM64-specific dependencies.

---

## 6. Application-Level Dependencies (Common Library)

Source: `common/CMakeLists.txt`, `vendor/cpp-httplib/CMakeLists.txt`

### 6.1 HTTP/HTTPS Support (cpp-httplib)

| Dependency | Type | Package | Notes |
|---|---|---|---|
| System OpenSSL >= 3.0.0 | Build + Runtime | `libssl-dev` (build), `libssl3` (runtime) | Default HTTPS option |
| BoringSSL | Build (fetched) | Fetched from Google at build time | Alternative: `-DLLAMA_BUILD_BORINGSSL=ON` |
| LibreSSL 4.2.1 | Build (fetched) | Fetched from OpenBSD at build time | Alternative: `-DLLAMA_BUILD_LIBRESSL=ON` |

CMake option: `LLAMA_OPENSSL=ON` (default) or alternatives above.

macOS additionally requires `CoreFoundation.framework` and `Security.framework` when
OpenSSL is enabled.

### 6.2 LLGuidance (Optional Structured Output)

| Dependency | Type | Notes |
|---|---|---|
| Cargo/Rust toolchain | Build tool | Required to compile Rust library |
| `llguidance` | Fetched at build time | From GitHub `guidance-ai/llguidance` |

CMake option: `LLAMA_LLGUIDANCE=ON` (default OFF)

---

## 7. Python Tool Dependencies

Source: `requirements/requirements-convert_hf_to_gguf.txt`

These are needed for model conversion tools (`convert_hf_to_gguf.py`), not for
building or running the C++ inference engine:

| Package | Version |
|---|---|
| `numpy` | ~=1.26.4 |
| `sentencepiece` | ~=0.2.0 |
| `transformers` | >=4.57.1,<5.0.0 |
| `gguf` | >=0.1.0 |
| `protobuf` | >=4.21.0,<5.0.0 |
| `torch` | ~=2.6.0 |

---

## 8. Cross-Compilation Toolchain for ARM64

Source: `.github/workflows/build-linux-cross.yml`, `cmake/arm64-*.cmake`

### 8.1 Linux Cross-Compilation to ARM64

| Dependency | Package |
|---|---|
| Cross-compiler toolchain | `crossbuild-essential-arm64` |
| ARM64 GCC | `gcc-14-aarch64-linux-gnu`, `g++-14-aarch64-linux-gnu` |
| ARM64 multiarch libraries | `dpkg --add-architecture arm64` + ports repos |
| ARM64 Vulkan (optional) | `libvulkan-dev:arm64` |

CMake toolchain variables:
```
CMAKE_SYSTEM_NAME=Linux
CMAKE_SYSTEM_PROCESSOR=aarch64
CMAKE_C_COMPILER=aarch64-linux-gnu-gcc
CMAKE_CXX_COMPILER=aarch64-linux-gnu-g++
CMAKE_FIND_ROOT_PATH=/usr/lib/aarch64-linux-gnu
```

### 8.2 macOS ARM64 (Apple Silicon)

Toolchain file: `cmake/arm64-apple-clang.cmake`
- Target triple: `arm64-apple-darwin-macho`
- Architecture: `-march=armv8.4-a`
- FP model: `-ffp-model=fast -fno-finite-math-only`

### 8.3 Windows ARM64

Toolchain file: `cmake/arm64-windows-llvm.cmake`
- Target triple: `arm64-pc-windows-msvc`
- Architecture: `-march=armv8.7-a`
- Compiler: Clang required (MSVC not supported for ARM)

### 8.4 Android ARM64

CMake variables:
```
CMAKE_TOOLCHAIN_FILE=$ANDROID_NDK/build/cmake/android.toolchain.cmake
ANDROID_ABI=arm64-v8a
ANDROID_PLATFORM=android-28
```

---

## 9. Docker Build Dependencies for ARM64

Source: `.devops/cpu.Dockerfile`

### Build stage (arm64):
```
build-essential git cmake libssl-dev
```

### Runtime stage (arm64):
```
libgomp1 curl
```

### With Vulkan (arm64):
Additional build: `libvulkan-dev glslc libxcb-xinput0 libxcb-xinerama0 libxcb-cursor-dev`
Additional runtime: `libvulkan1 mesa-vulkan-drivers libglvnd0 libgl1 libglx0 libegl1 libgles2`

---

## 10. Summary: Minimal ARM64 Build

For a minimal CPU-only ARM64 build of llama.cpp:

**Build-time:**
```
cmake >= 3.14
gcc/g++ or clang/clang++ (with ARM64 support)
libssl-dev          (for HTTPS support; optional)
```

**Runtime:**
```
libgomp1            (OpenMP runtime)
libssl3             (if HTTPS enabled)
```

**Recommended for optimized ARM64 builds, add:**
```
libopenblas-dev     (BLAS acceleration)
```

And build with:
```
cmake -DGGML_CPU_KLEIDIAI=ON -DGGML_BLAS=ON -DGGML_BLAS_VENDOR=OpenBLAS ..
```

---

## 11. Public API for ARM64 Feature Queries

Source: `ggml/include/ggml-cpu.h`

```c
int ggml_cpu_has_neon(void);
int ggml_cpu_has_arm_fma(void);
int ggml_cpu_has_fp16_va(void);
int ggml_cpu_has_dotprod(void);
int ggml_cpu_has_matmul_int8(void);
int ggml_cpu_has_sve(void);
int ggml_cpu_get_sve_cnt(void);       // SVE vector length in bytes
int ggml_cpu_has_sme(void);
```

These return `1`/`0` based on compile-time `GGML_USE_*` macros and are available
for runtime introspection of which features were compiled in.
