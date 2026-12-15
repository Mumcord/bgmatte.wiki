# bgmatte

**bgmatte** is a Rust crate for realtime background blur and background replacement in camera pictures. It finds the person in each frame with the MediaPipe Selfie Segmenter (run by ONNX Runtime on the CPU), snaps the mask to hair and shoulders with a guided filter, smooths it over time without ghosting, and then blurs the background or replaces it with an image, in place, in the frame's own buffer. Once warmed up, processing a frame allocates nothing.

- Frames in NV12 (processed in place), RGB or RGBA.
- Quality levels Auto, Best and Light; Auto measures what the machine can do and steps down when it falls behind or runs on battery.
- Both models are bundled in the crate; nothing is downloaded at build or run time.
- Licence: `MIT OR Apache-2.0` (the bundled models are Apache-2.0). Minimum Rust version: 1.92.

## Status

**0.3, best effort.** bgmatte was extracted from [Mumcord](https://github.com/Mumcord/mumcord), a voice and video chat client for Mumble servers, where it runs the camera background effects in calls. It was measured on few machines; timing reports and issues are welcome. Below 1.0, the interface may change in any release; changes are listed in the [CHANGELOG](https://github.com/Mumcord/bgmatte/blob/main/CHANGELOG.md).

## Pages

- [[Getting Started|Getting-Started]]: install, ONNX Runtime, the first blurred frame
- [[Cargo Features|Cargo-Features]]: the `onnx` feature and what `default-features = false` changes
- [[Frame Formats and Color|Frame-Formats-and-Color]]: NV12, RGB, RGBA, BT.601 and BT.709
- [[Backgrounds]]: blur strength and background images
- [[Quality and Performance|Quality-and-Performance]]: levels, the load monitor, timing
- [[Custom Segmenters|Custom-Segmenters]]: your own model or known masks
- [[Releases]]: what changed in 0.1, 0.2 and 0.3

## Links

- Crate: <https://crates.io/crates/bgmatte>
- API documentation: <https://docs.rs/bgmatte>
- Repository, issues and pull requests: <https://github.com/Mumcord/bgmatte>
