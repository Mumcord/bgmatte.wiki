# Cargo Features

bgmatte has two Cargo features. Both run the same two bundled MediaPipe Selfie Segmenter models; they differ in the inference engine.

| Feature | Default | What it adds |
| --- | --- | --- |
| `onnx` | on | The bundled models run by ONNX Runtime through the `ort` crate. ONNX Runtime is a native library your application provides and bgmatte loads at run time. |
| `rten` | off | The bundled models run by [RTen](https://github.com/robertknight/rten), an inference engine written in Rust. Nothing to install or ship. Needs Rust 1.94. Comes with the first release after 0.4 (expected 0.5). |

## With `onnx` (the default)

```toml
[dependencies]
bgmatte = "0.4"
```

You get everything, including:

- `OnnxSegmenter`, the bundled models as a `Segmenter`
- `Effects::new`, the complete effect with the bundled models
- `init_runtime` and `availability`, to load and check ONNX Runtime (see [[Getting Started|Getting-Started]])

## With `rten`

```toml
[dependencies]
bgmatte = { version = "0.5", default-features = false, features = ["rten"] }
```

You get:

- `RtenSegmenter`, the bundled models as a `Segmenter`, made with `RtenSegmenter::new(shape, &pool)`
- `RtenThreadPool`, the threads the models run on
- `Effects::new` and `Effects::with_backend`, with the `Backend` enum

**Threads.** The models run on a pool of threads owned by the effect (named `rten-0`, `rten-1`, …), never on the caller's thread and never on a pool shared with other work; the caller waits for the result. The default is as many threads as the CPU has, at most 4. Choose another count with `Backend::Rten { threads }`, or make an `RtenThreadPool::new(n)` yourself and share it between your own `RtenSegmenter`s.

**Allocation.** This is the one exception to "a warmed-up frame allocates nothing": RTen 0.28 allocates the model's intermediate tensors and its output on every inference and frees them before the inference returns. Measured on Linux x86-64: about 400 allocations, 4.2 MiB in total for the square model and 2.4 MiB for the landscape model, per inference. The rest of the frame allocates nothing. `cargo run --release --example bench --features rten` prints the numbers for your machine.

**Same masks.** RTen's masks differ from ONNX Runtime's by at most 3.5e-5 (on a 0 to 1 scale) on the test pictures; CI checks both models against a tolerance of 1e-4.

**Speed.** On an AMD Ryzen 7 5800X3D, one full-level inference takes 3.6 ms with RTen on 4 threads and 3.4 ms with ONNX Runtime on one thread; on one thread RTen needs about 10 ms. Loading both models takes 3 ms with RTen and 30 to 45 ms with ONNX Runtime. See [[Quality and Performance|Quality-and-Performance]].

## With both

```toml
[dependencies]
bgmatte = { version = "0.5", features = ["rten"] }
```

`Effects::new` uses ONNX Runtime. Choose RTen explicitly:

```rust
use bgmatte::{Backend, Background, Config, Effects};

let effects = Effects::with_backend(
    Config::new(30, Background::Blur { strength: 60 }),
    Backend::rten(),
);
```

| `onnx` | `rten` | `Effects::new` uses |
| --- | --- | --- |
| on | off | ONNX Runtime |
| off | on | RTen |
| on | on | ONNX Runtime (RTen with `Effects::with_backend`) |
| off | off | `Effects::new` does not exist; use `Effects::with_segmenters` |

## Without either

When you bring your own `Segmenter` (another inference backend, or known masks), turn the default off:

```toml
[dependencies]
bgmatte = { version = "0.4", default-features = false }
```

**Stays:** `Pipeline`, `Effects::with_segmenters`, the `Segmenter` trait and `ModelShape`, `Background` and `BackgroundImage`, frames (`Frame`, `PixelFormat`, `YuvEncoding`), and the quality controller (`Quality`, `Level`, `LevelController`, `Load`), plus `Config`, `Stats` and `Error`.

**Goes away:** `OnnxSegmenter`, `RtenSegmenter`, `RtenThreadPool`, `Backend`, `Effects::new`, `Effects::with_backend`, `init_runtime` and `availability`. Neither the `ort` bindings, RTen nor the two bundled models (about 0.9 MB) are built in. The repository's `bench` example needs `onnx` or `rten`, `replace_background` needs `onnx`.

See [[Custom Segmenters|Custom-Segmenters]] for how to plug in your own model.

## History

- `onnx` was added in 0.3, on the idea of @chriexpe ([#5](https://github.com/Mumcord/bgmatte/issues/5)). In that issue, turning it off removed `ort`, `ort-sys`, `libloading` and `smallvec` from the dependency tree of the standalone crate (32 to 28 packages).
- `rten` was added after 0.4 ([#15](https://github.com/Mumcord/bgmatte/issues/15)), on the measurements and the approach of @chriexpe.
