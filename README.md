# FFmpeg PR 26396 review-fix CI

This repository runs the verification for the JPEG 2000 DWT performance series in
FFmpeg PR #26396 and the fixes for review comment 96418.

The five signed commits are not pushed as a branch because GitHub rejects the
author email (`justsrc@noreply.code.ffmpeg.org`) under the account's email-privacy
setting. Instead, `assets/pr26396-fixes.bundle` contains the exact commit objects on
top of `ci/pr26396-base` in [justsrc/FFmpeg](https://github.com/justsrc/FFmpeg). Each
job checks out that base commit, fetches the bundle, and verifies the resulting tip
is `db7670b2473ff2304c2d0819aaa7a517bbb70e53`.

## Jobs

- **FATE (gcc)** and **FATE (clang)**: builds FFmpeg, runs the `jpeg2000dwt` unit
  test and all of `fate-j2k-dwt` and `fate-jpeg2000dec` (16 cases). The GCC job also
  fails if the compiler reports an uninitialized variable in `jpeg2000dwt.c`.
- **i686 Clang FATE**: configures an i686 build with `-m32`, asserts
  `ARCH_X86_32` is enabled, verifies the test binary is 32-bit ELF, and runs the
  unit test and `fate-j2k-dwt`. This is the configuration from finding 2.
- **Tiled-image memory**: builds the base and fixed decoders and decodes the
  synthetic 8192x4096 image with 512 tiles of 16x4096. The fixed peak RSS must be
  within 16 MiB of the base, and both outputs must have identical CRCs. This is the
  regression from finding 1.
- **ASan and LSan**: builds with `--toolchain=clang-asan`, runs the unit test,
  decodes the tiled image, and runs both FATE targets under ASan/LSan.
- **4K DCP corpus (ASan and LSan)**: decodes the 240-frame 4096x1714 XYZ 12-bit
  DCI corpus at 1, 4 and 8 threads under ASan/LSan, checks the SHA-256, verifies
  all 240 frames were produced, and requires identical per-frame CRCs across
  thread counts.
- **Malformed corpus fuzz (ASan and LSan)**: runs the 2268 malformed and
  truncated JPEG 2000 inputs from the validation fuzz corpus, one ASan+LSan
  process per input, and fails on any sanitizer marker, crash or timeout.
- **Windows MSVC x86 FATE**: builds with 32-bit MSVC (`cl.exe`, `arch: x86`),
  asserts `ARCH_X86_32` is enabled and `sizeof(void *) == 4`, then runs the unit
  test and `fate-j2k-dwt`. This covers the MSVC x86 configuration that the
  `ARCH_X86_32` guard in finding 2 is meant to protect.

## Manual run

Use **Actions → PR 26396 review fixes → Run workflow**.
