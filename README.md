# ImageProcessingWithAssemblyX86

High-performance grayscale image processing and 3×3 convolution in x86-64 AVX2 Assembly (NASM) with C benchmark harnesses and a geometric MNIST digit-recognition pipeline.

![C](https://img.shields.io/badge/Language-C-00599C?logo=c&logoColor=white)
![Assembly](https://img.shields.io/badge/Assembly-x86--64%20AVX2-654FF0?logo=assemblyscript&logoColor=white)
![NASM](https://img.shields.io/badge/Assembler-NASM-4A5568)
![SIMD](https://img.shields.io/badge/SIMD-256--bit%20AVX2-0078D4)

---

## Overview

`ImageProcessingWithAssemblyX86` explores accelerating grayscale image filtering using x86-64 **AVX2 SIMD** instructions written in **NASM**, paired with pure-C reference implementations for timing comparisons (`clock_gettime` in milliseconds and Megapixels/sec).

The project also includes `CVR.c`, which combines the external assembly filter (`apply_filter_simd`) with a scalar C baseline and a geometric template-matching digit recognizer tested against the bundled `mnist_png/` dataset.

> **Platform Requirement:** Linux / WSL2 on an x86-64 CPU with **AVX2** support (`elf64` output format).

## Features & Highlights

- **AVX2 SIMD Copy (`fast_copy.asm`):** Minimal 32-byte (256-bit) memory copy using `vmovdqu` and `vzeroupper`.
- **AVX2 Horizontal Edge Filter (`kernel.asm`):** Processes **32 pixels per iteration** with saturating unsigned subtraction (`vpsubusb`), bitwise OR (`vpor`) for `|right - left|`, and left shift (`vpsllw`) for 4× brightness scaling, plus a scalar fallback loop for row edges.
- **AVX2 3×3 Convolution (`kernelConvolution.asm`):** Processes **16 pixels per iteration** by zero-extending 8-bit pixels to 16-bit lanes (`vpmovzxbw`), broadcasting kernel coefficients (`vpbroadcastw`), multiplying (`vpmullw`), and accumulating (`vpaddw`). Currently defines weights `[1, 2, 1; 2, 4, 2; 1, 2, 1]` and `threshold_val = 255`.
- **C Reference Benchmarks:**
  - `highLevelTest.c` — Scalar horizontal edge detector (`|right - left| * 4`, clamped to `255`).
  - `highLevelTestConvolution.c` — Scalar 3×3 convolution (`[-2, -1, 0; -1, 1, 1; 0, 1, 2]`, absolute value and clamp to `255`).
- **Digit Recognition Pipeline (`CVR.c`):** Scalar 4-neighbor Laplacian edge baseline (`|sum| > 31 ? 255 : 0`) plus `recognize_digit_advanced()`, which computes a tight bounding box, applies a fast aspect-ratio check (`< 0.40`) for digit `1`, builds a normalized 3×3 density grid, and runs template matching.

## Project Structure

```text
ImageProcessingWithAssemblyX86/
├── CVR.c                        # Main C driver: SIMD hook, C Laplacian baseline, digit recognizer
├── fast_copy.asm                # Minimal 256-bit AVX copy example (32 bytes via YMM0)
├── kernel.asm                   # AVX2 horizontal edge-detection filter (32 px/iter + scalar tail)
├── kernelConvolution.asm        # AVX2 3×3 convolution kernel (16 px/iter)
├── highLevelTest.c              # C benchmark for horizontal edge filter
├── highLevelTestConvolution.c   # C benchmark for 3×3 convolution filter
├── download.jpeg                # Sample input image
├── mnist_detected_mosaic.jpg    # Generated MNIST detection mosaic
├── mnist_png/                   # Bundled MNIST PNG digit dataset (10,000+ images)
├── .gitignore
└── README.md
```

## Build & Run

### Prerequisites

- `nasm` (ELF64 target)
- `gcc` (with `-lm`)
- x86-64 CPU supporting **AVX2**
- `stb_image.h` and `stb_image_write.h` in the include path (required by the `.c` files)

### 1. Run `CVR.c` with `kernelConvolution.asm`

```bash
nasm -f elf64 kernelConvolution.asm -o kernel.o \
  && gcc -c CVR.c -o test.o \
  && gcc -no-pie test.o kernel.o -o my_program -lm \
  && ./my_program
```

### 2. Run Pure-C Convolution Benchmark (`highLevelTestConvolution.c`)

```bash
gcc -c highLevelTestConvolution.c -o test.o \
  && gcc test.o -o my_program -lm \
  && ./my_program
```

### 3. Swap in `kernel.asm` (Horizontal Edge Filter)

You can assemble `kernel.asm` in place of `kernelConvolution.asm` since both export `apply_filter_simd`:

```bash
nasm -f elf64 kernel.asm -o kernel.o \
  && gcc -D_POSIX_C_SOURCE=199309L -c CVR.c -o test.o \
  && gcc -no-pie test.o kernel.o -o my_program -lm \
  && ./my_program
```

### 4. Run Pure-C Horizontal Edge Benchmark (`highLevelTest.c`)

```bash
gcc -D_POSIX_C_SOURCE=199309L highLevelTest.c -o my_program -lm && ./my_program
```

## Notes & Caveats

- `highLevelTest.c` and `highLevelTestConvolution.c` declare `extern void apply_filter_simd(...)` but currently invoke `apply_filter_c(...)` in `main()`.
- `highLevelTest.c` loads and overwrites `output.jpeg`; `highLevelTestConvolution.c` expects `download - Copy.jpeg`.
- Both pure-C benchmark files have `#define _POSIX_C_SOURCE 199309L` commented out; pass `-D_POSIX_C_SOURCE=199309L` if `clock_gettime` requires it under strict C standards.
- `stb_image.h` and `stb_image_write.h` are `#include`d by the C sources; ensure they are available in the project directory if compiling from a fresh checkout.
- The previous README referenced `test.c`, which is not present in the repository root (`CVR.c`, `highLevelTest.c`, and `highLevelTestConvolution.c` are available instead).
- In `kernelConvolution.asm`, the comment mentions a "High-Gain Laplacian", while the actual coefficients in `.data` are `[1, 2, 1; 2, 4, 2; 1, 2, 1]` (a weighted smoothing kernel).

## License

No license file is included in this repository. All rights remain with the author unless otherwise specified.

---

<p align="center">Maintained by <a href="https://github.com/sadranosaurusrex">@sadranosaurusrex</a></p>
