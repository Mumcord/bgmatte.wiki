# Cargo Features

bgmatte has one Cargo feature.

| Feature | Default | What it adds |
| --- | --- | --- |
| `onnx` | on | The two bundled MediaPipe Selfie Segmenter models, run by ONNX Runtime through the `ort` crate |

## With `onnx` (the default)

```toml
[dependencies]
bgmatte = "0.3"
```

You get everything, including:

- `OnnxSegmenter`, the bundled models as a `Segmenter`
- `Effects::new`, the complete effect with the bundled models
- `init_runtime` and `availability`, to load and check ONNX Runtime (see [[Getting Started|Getting-Started]])

## Without `onnx`

When you bring your own `Segmenter` (another inference backend, or known masks), turn the feature off:

```toml
[dependencies]
bgmatte = { version = "0.3", default-features = false }
```

**Stays:** `Pipeline`, `Effects::with_segmenters`, the `Segmenter` trait and `ModelShape`, `Background` and `BackgroundImage`, frames (`Frame`, `PixelFormat`, `YuvEncoding`), and the quality controller (`Quality`, `Level`, `LevelController`, `Load`), plus `Config`, `Stats` and `Error`.

**Goes away:** `OnnxSegmenter`, `Effects::new`, `init_runtime` and `availability`. Neither the `ort` bindings nor the two bundled models (about 0.9 MB) are built in. The repository's examples (`bench`, `replace_background`) need the feature.

See [[Custom Segmenters|Custom-Segmenters]] for how to plug in your own model.

The feature was added in 0.3, on the idea of @chriexpe ([#5](https://github.com/Mumcord/bgmatte/issues/5)). In that issue, turning it off removed `ort`, `ort-sys`, `libloading` and `smallvec` from the dependency tree of the standalone crate (32 to 28 packages).
