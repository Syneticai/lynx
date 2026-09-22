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
| Jetson with **TensorRT 8.x** | `pip install --extra-index-url https://syneticai.github.io/lynx/simple golynx-jp6-1` |
| Jetson with **TensorRT 10** | `pip install --extra-index-url https://syneticai.github.io/lynx/simple golynx-jp6-2` |

### Which Jetson lane

**Your TensorRT version decides, not your JetPack version.** Check it first:

```bash
dpkg -l | grep -i tensorrt        # or: python3 -c "import tensorrt; print(tensorrt.__version__)"
```

- **`golynx-jp6-1`** does not require TensorRT. It runs through the CUDA execution
  provider, so it works across JetPack 6.x including 6.0 / TensorRT 8.6. Start here if you
  are unsure.
- **`golynx-jp6-2`** is built against native TensorRT and needs **TensorRT 10**
  (`libnvinfer.so.10`) present at import. On a TensorRT 8.x device it installs cleanly and
  then fails with `libnvinfer.so.10: cannot open shared object file` — that message means
  you want `jp6-1`.

The names are historical; the two wheels carry the same platform tag, so pip cannot choose
between them for you.

> **Install the Jetson SDK in its own virtual environment.** Packages that pull a generic
> CUDA build — `torch`, `ultralytics` and anything depending on them — ship CUDA 13
> libraries that collide with the Jetson's native CUDA 12.2 when both are loaded in one
> interpreter. The symptom is a **`Bus error (core dumped)` on `import lynx`**, with
> nothing pointing at the real cause. A clean venv removes it:
>
> ```bash
> python3 -m venv ~/lynx-env && source ~/lynx-env/bin/activate
> pip install --extra-index-url https://syneticai.github.io/lynx/simple golynx-jp6-1
> ```
>
> Export your YOLO models in a separate environment.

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
