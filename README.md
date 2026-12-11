# flash_attention_wheel

FlashAttention 2.8.3 wheel for Linux x86_64, CPython 3.12 and PyTorch
2.10.0+cu128 with C++11 ABI enabled. The binary includes H100 sm_90 images.

The wheel was reconstructed from a verified installed distribution. It bundles
the required GCC C++ runtime libraries with relative loader paths. FlashAttention
and GCC runtime license files are included in the wheel.

Download the wheel, `wheel-manifest.json` and `SHA256SUMS` from the
[pinned release](https://github.com/xmwpy/flash_attention_wheel/releases/tag/flash-attn-2.8.3-cu128-torch2.10-cp312).
Run `sha256sum --check SHA256SUMS` after downloading both the wheel and manifest.

`job-data.json` provides the download entry to merge into a batch job's `data`
array. The job downloader stages the wheel in `LAB_DATA`. Install PyTorch
2.10.0+cu128 and the pinned dependencies before installing this wheel.

The wheel passed package file hash verification, installation in an isolated
virtual environment, and native CUDA extension imports. That validation
environment inherits the source PyTorch dependencies. H100 forward/backward
execution and installation in the batch service's fresh container remain pending.

The wheel and its bundled runtime reference GLIBC symbols up to 2.26. Other
dependencies, including PyTorch, impose their own system requirements. The
complete build and validation record is in `wheel-manifest.json`.
