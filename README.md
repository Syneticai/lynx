<p align="center">
  <img src="Assets/LYNX-Logo-Red.svg" alt="LYNX" width="320">
</p>

# LYNX

Object detection where every measurement arrives with its own provenance — so you can
always tell a measured metre from an assumed one.

```bash
pip install golynx
```

```python
import lynx

with lynx.open_standard("yolo26n.onnx") as model:
    frame = model.predict("street.jpg")
    for d in frame.detections:
        print(d.class_name, d.box.trust.confidence)
```

The distribution is `golynx`; the module is `lynx`.

## Two ways in

**A model you already have** — `.lnx`, `.lnxp`, or a raw ONNX export. No registry, no
network. Dispatches on the file's contents, not its extension:

```python
model = lynx.open_standard("yolo26n.onnx")
```

**A catalogue model by slug** — fetched, licence-checked, cached:

```python
model = lynx.open("your-model-slug")
```

Metadata a foreign graph doesn't carry is deduced when it opens. `probe_config()` works out
what an unfamiliar export needs by running it. `autotune()` returns ranked evidence without
applying anything, so a coin-flip stays visibly a coin-flip.

## Every value carries a Trust

The same fields on a box, a depth, a mask and a keypoint:

| field | meaning |
|---|---|
| `confidence` | a belief in [0, 1] |
| `margin` | plus-or-minus in the value's own units — `None` when nothing reports one, never `0`, because `0` reads as exact |
| `raw` | the value before the SDK adjusted it |
| `source` | where the number came from |
| `derivations` | every derivation that went into it |

`source` separates what the model was trained to report (`TRAINED`, `TRAINED_RELATIVE`,
`TRAINED_SIZE`, `TRAINED_RANGE`) from what the SDK worked out for you (`DERIVED_DEPTH`,
`DERIVED_DECLARED_HEIGHT`, `DERIVED_ASSUMED_FOCAL`, `DERIVED_POPULATION`,
`DERIVED_ASSUMED_POSTURE`).

A bare detection export has no depth head, yet every detection still reports a depth —
because the SDK knows roughly how big a bus is. That reading is honest about itself: it
comes back `DERIVED_ASSUMED_FOCAL` with a wide margin. Hand it camera intrinsics and the
same reading becomes `DERIVED_DECLARED_HEIGHT` with a much tighter one.

## Heads

`BOUNDING_BOX`, `ORIENTED_BOUNDING_BOX`, `SEGMENTATION`, `INSTANCE_SEGMENTATION`, `DEPTH`,
`POSE`, `CLASSIFICATION`, `REID`, `TEXT_RECOGNITION`, `AMODAL_BOX`, `YAW_3D`, `METRIC_SIZE`,
`RANGE`, `DENSITY`. A model exposes what it declares; ask for the tasks you want.

## Geometry

```python
cam = lynx.Intrinsics(fx=800, fy=800, cx=405, cy=540)

for d in frame.detections:
    p = d.position_3d(cam)          # metres, +z forward
    print(d.class_name, p.z, d.depth.value, d.depth.trust.source)
```

Depth, 3D position, real-world size and surface-to-surface distance are computed in the SDK
rather than left to the caller.

## Platforms

Python 3.10 – 3.14 on Linux x86-64 (`manylinux_2_34`), macOS Apple silicon, and Windows x64.

CUDA and Jetson JetPack 6 builds are too large for PyPI and are served separately:

```bash
pip install --extra-index-url https://syneticai.github.io/lynx/simple golynx-gpu
pip install --extra-index-url https://syneticai.github.io/lynx/simple golynx-jp6-2
```

## Documentation

- **Full docs:** https://golynx.ai/docs — install, API reference (Python · C · Swift · Kotlin · Java), recipes, models.
- **In this repo:** [`docs/`](docs/) — the same docs as Markdown.
- **For AI coding agents:** [`llms.txt`](llms.txt) — an index of the docs as raw Markdown.

## Other languages

Swift, Kotlin, Java (JVM), Node and React Native bindings are available — contact Synetic AI.

---

© Synetic AI
