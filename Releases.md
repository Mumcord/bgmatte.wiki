# Releases

A short summary of each release. The full list is in the [CHANGELOG](https://github.com/Mumcord/bgmatte/blob/main/CHANGELOG.md); every version is on [crates.io](https://crates.io/crates/bgmatte/versions) and has a tag in the repository. Below 1.0, interface changes may happen in any release and are listed in the changelog.

## 0.3.0 (2026-12-16)

- **Cargo feature `onnx`**, on by default. With `default-features = false`, the `ort` bindings and the bundled models are left out; `Pipeline`, `Effects::with_segmenters`, custom segmenters, background images and the quality controller keep working. See [[Cargo Features|Cargo-Features]].
- **`Pipeline::with_encoding` and `YuvEncoding`** for NV12 frames in BT.601 or BT.709, each in limited or full range, without converting the frames. `Pipeline::new` stays BT.601 limited range. See [[Frame Formats and Color|Frame-Formats-and-Color]].

## 0.2.0 (2026-12-16)

- **`Pipeline::reset_history`** clears temporal smoothing and inference timing after stream discontinuities. See [[Quality and Performance|Quality-and-Performance]].
- **Blur strength 0 now leaves the background sharp.** The light blur fades in up to strength 25, then gives way to the strong blur at 100. Before, 0 was already the light blur. See [[Backgrounds]].

## 0.1.0 (2026-11-15)

First release, extracted from Mumcord's camera effects and relicensed under `MIT OR Apache-2.0`:

- Person segmentation with the bundled MediaPipe Selfie Segmenter (square and landscape), run by ONNX Runtime on the CPU, loaded at run time.
- `Pipeline` with guided-filter edges, temporal smoothing, background blur and background images with light wrap; no allocation per frame once warmed up.
- Frames as NV12 (in place), RGB and RGBA.
- Quality levels Auto, Best and Light with the load monitor `LevelController`.
- `Effects`, the complete effect for one camera, with `Stats`; `Effects::with_segmenters` and the `Segmenter` trait for own models or known masks.
- `BackgroundImage` for PNG, JPEG and WebP with size limits for untrusted files.
- Examples `replace_background` and `bench`.

## Thanks

Thanks to @chriexpe for the contributions in [#4](https://github.com/Mumcord/bgmatte/pull/4) (`Pipeline::reset_history`) and [#7](https://github.com/Mumcord/bgmatte/pull/7) (sharp background at blur strength 0), and for the ideas behind [#5](https://github.com/Mumcord/bgmatte/issues/5) (the `onnx` feature) and [#6](https://github.com/Mumcord/bgmatte/issues/6) (BT.709 and full-range NV12).
