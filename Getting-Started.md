# Getting Started

## Install

```toml
[dependencies]
bgmatte = "0.3"
```

This builds the default feature `onnx` with the two bundled models. If you bring your own segmenter, see [[Cargo Features|Cargo-Features]].

## ONNX Runtime at run time

bgmatte does not ship ONNX Runtime and never downloads it. Your application provides the library, and bgmatte loads it at run time (the `load-dynamic` mode of the `ort` crate). A program therefore starts and runs without it: the effect reports `Error::Unavailable` with the reason, and frames pass unchanged.

- **Version:** ONNX Runtime 1.23 or newer; 1.23.2 is tested.
- **Where to get it:** the official CPU builds from [Microsoft's ONNX Runtime releases](https://github.com/microsoft/onnxruntime/releases/tag/v1.23.2), for example `onnxruntime-linux-x64-1.23.2.tgz`, `onnxruntime-win-x64-1.23.2.zip` or `onnxruntime-osx-arm64-1.23.2.tgz`. The library is in the archive's `lib/` folder. ONNX Runtime is MIT-licensed; ship its licence with your application.

bgmatte looks for the library in this order:

1. `bgmatte::init_runtime(path)`, with the path to the library (for example next to your executable). Call it before the first frame.
2. The environment variable `ORT_DYLIB_PATH`.
3. The platform's library name (`onnxruntime.dll`, `libonnxruntime.so`, `libonnxruntime.dylib`) on the system's library search path.

ONNX Runtime is loaded once per process, and the first attempt decides. A later `init_runtime` call returns that first result and ignores its path. `bgmatte::availability()` tells you whether it worked and, if not, why; when `init_runtime` was not called, it loads from places 2 and 3.

```rust
fn check_runtime() {
    // Either load from a known place ...
    if let Err(err) = bgmatte::init_runtime("/opt/onnxruntime/lib/libonnxruntime.so.1.23.2") {
        eprintln!("{err}");
    }
    // ... or just ask; this loads from ORT_DYLIB_PATH or the library search path if needed.
    match bgmatte::availability() {
        Ok(()) => println!("background effects available"),
        Err(err) => println!("background effects off: {err}"),
    }
}
```

The models run on one CPU thread with spinning worker threads switched off, to leave room for camera capture and encoding.

## First example: blur a frame

`Effects` is the easiest entry point. It owns the pipeline and the models, creates the models when the first frame needs them, and picks the quality level.

```rust
use std::time::Duration;
use bgmatte::{Background, Config, Effects, Frame};

fn main() -> Result<(), bgmatte::Error> {
    // Optional: without this, ORT_DYLIB_PATH or the system's library search path is used.
    bgmatte::init_runtime("/opt/onnxruntime/lib/libonnxruntime.so.1.23.2")?;

    // 30 fps camera, blur strength 60 (0 = sharp, 100 = strong).
    let mut effects = Effects::new(Config::new(30, Background::Blur { strength: 60 }));

    let (width, height) = (1280, 720);
    let mut rgba = vec![0u8; width * height * 4];
    // For every camera frame, in order, with its capture timestamp:
    effects.process(
        Frame::rgba(&mut rgba, width as u32, height as u32),
        Duration::from_millis(33),
    )?;

    println!("{:?}", effects.stats());
    Ok(())
}
```

Things to know:

- `process` works in place. On every error, the frame is left unchanged.
- `Effects` runs on the caller's thread. A camera pipeline usually runs it on a thread of its own between capture and encoder, and drops frames that arrive while one is still being processed.
- Feed the frames of one camera in order, with their capture timestamps: the temporal smoothing keeps history from frame to frame.
- `set_background`, `set_quality` and `set_on_battery` change the effect while frames keep coming.
- `stats()` returns the running level, the load, the median time per frame, whether the machine is too busy for 15 fps, the number of processed frames, and why the effect is off if ONNX Runtime is missing (`Stats::unavailable`).
- Frame sides must be at least 64 pixels and divisible by 8; rows must be tightly packed. See [[Frame Formats and Color|Frame-Formats-and-Color]].

## Examples in the repository

Both need ONNX Runtime (`ORT_DYLIB_PATH`) and the `onnx` feature:

- `cargo run --release --example replace_background -- photo.jpg out.png blur=80` blurs the background of a photo; pass an image file instead of `blur=80` to replace it.
- `cargo run --release --example bench -- [photo]` measures the time per 720p frame, see [[Quality and Performance|Quality-and-Performance]].
