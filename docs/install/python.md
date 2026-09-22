# Install — Python

> **LYNX SDK 1.0** · see [Supported platforms & versions](../support.md)

<!-- HUMAN -->
```bash
pip install golynx
```

Python **3.10–3.14** · the distribution is `golynx`, the module is `lynx`.

<!-- LLM -->

The SDK ships as the `golynx` distribution: a prebuilt binary wheel (the obfuscated C core + ONNX Runtime + crypto + image codecs, all bundled — no system libraries to install) plus a thin numpy-first Python surface. `numpy` is the only Python runtime dependency and is pulled in automatically.

## pip install

```bash
pip install golynx
```

**The distribution is `golynx`; the import is `lynx`.** They differ because `lynx` on PyPI
is an unrelated project registered in 2014 — `pip install lynx` gets that, not this. The
split is the same shape as `pillow` installing as `PIL`:

```python
import lynx                     # correct, after `pip install golynx`
```

`golynx` covers Linux x86-64, macOS Apple silicon and Windows x64, and runs on CPU.

## Accelerator builds

The CUDA and Jetson wheels are too large for PyPI, so they come from our own package index.
**It is public — no credentials, nothing to request:**

```
https://syneticai.github.io/lynx/simple
```

| your hardware | install |
|---|---|
| NVIDIA desktop / server (CUDA) | `pip install --extra-index-url https://syneticai.github.io/lynx/simple golynx-gpu` |
| Jetson, **JetPack 6.2** (Orin Nano, L4T R36.5.0) | `pip install --extra-index-url https://syneticai.github.io/lynx/simple golynx-jp6-2` |
| Jetson, **JetPack 6.1** (AGX Orin, L4T R36.4.4) | `pip install --extra-index-url https://syneticai.github.io/lynx/simple golynx-jp6-1` |

Check your JetPack with `cat /etc/nv_tegra_release` if you are not sure which lane you
need. The two Jetson wheels carry the same platform tag, so pip cannot choose between them
for you — that is why they have separate names.

Install **one** of these, not `golynx` as well: each is a complete SDK and they all provide
the same `lynx` module.

Optional extras:

```bash
pip install "golynx[cli]"      # the `lynx` CLI (adds opencv-python)
```

## Verify

```python
import lynx
print(lynx.version())          # "1.0.x"
print(lynx.available_providers())   # (<Provider.CPU>, <Provider.CUDA>, ...) on this host
```

Or from the shell (the wheel installs a `lynx` console script):

```bash
lynx --version
```

## GPU notes

- The GPU wheel bundles ONNX Runtime's CUDA/TensorRT provider libraries but relies on the **host's** CUDA toolkit + cuDNN at runtime (NVIDIA's redistribution terms; every realistic GPU host already has them).
- If `lynx.available_providers()` doesn't list `Provider.CUDA`, the usual missing piece is cuDNN: `pip install nvidia-cudnn-cu12` (matches the bundled ORT's cuDNN 9 requirement).
- Select GPUs/threads once at startup before any `open`/`predict`: `lynx.set_workers(gpus=1)` (first GPU) or `lynx.set_workers(gpus=[0, 2], cpus=12)`. CPU-only: `lynx.set_workers(cpus=8)`.

## Notes

- No keys needed for public models (e.g. `lynx-basic`, `lynx-ocr-fleet`) — the SDK mints a per-device trial on first load. For a licensed model, call `lynx.set_license("lnx_…")` once at startup before the first `lynx.open`.
- First `lynx.open` does a network fetch + verify + cache (a few seconds); run it off the UI thread. Later loads are local.
- Next: [`recipes/python-detection.md`](../recipes/python-detection.md) for a complete working integration.
