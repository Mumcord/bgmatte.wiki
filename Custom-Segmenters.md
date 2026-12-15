# Custom Segmenters

The segmenter is the part that finds the person. bgmatte ships one (`OnnxSegmenter`, the bundled MediaPipe Selfie Segmenter, behind the `onnx` feature), but anything that implements the `Segmenter` trait fits the pipeline: another model, another inference backend, or known masks (for example recorded masks in tests).

## The `Segmenter` trait

```rust
pub trait Segmenter: Send {
    /// The input size this segmenter expects.
    fn shape(&self) -> ModelShape;

    /// Writes the person mask for `rgb` into `mask`.
    fn segment(&mut self, rgb: &[f32], timestamp: Duration, mask: &mut [f32]) -> Result<(), Error>;
}
```

- `shape()` returns a `ModelShape`: `Square` (256×256, used at `Level::Full`) or `Landscape` (256×144, used at `Level::Light`). `ModelShape::size()` gives width and height.
- `rgb` is planar at that size (`3 × h × w`: all red values, then all green, then all blue), with values in `0.0..=1.0`.
- `mask` has `h × w` values to fill with `0.0` (background) … `1.0` (person).
- `timestamp` is the frame's timestamp, for segmenters that replay known masks.
- Any error leaves the frame unchanged.

## Example: a known mask

This segmenter marks a centred rectangle as the person. It works with or without the `onnx` feature.

```rust
use std::time::Duration;
use bgmatte::{Background, Frame, ModelShape, Pipeline, Segmenter};

/// Treats the middle half of the picture as the person.
struct CentreMask {
    shape: ModelShape,
}

impl Segmenter for CentreMask {
    fn shape(&self) -> ModelShape {
        self.shape
    }

    fn segment(
        &mut self,
        _rgb: &[f32],
        _timestamp: Duration,
        mask: &mut [f32],
    ) -> Result<(), bgmatte::Error> {
        let (w, h) = self.shape.size();
        for y in 0..h {
            for x in 0..w {
                let inside = x >= w / 4 && x < w * 3 / 4 && y >= h / 4;
                mask[y * w + x] = if inside { 1.0 } else { 0.0 };
            }
        }
        Ok(())
    }
}

fn blur_with_known_mask(nv12: &mut [u8], width: u32, height: u32) -> Result<(), bgmatte::Error> {
    let mut pipeline = Pipeline::new(width, height, Background::Blur { strength: 80 })?;
    let mut segmenter = CentreMask { shape: ModelShape::Square };
    pipeline.process(Frame::nv12(nv12, width, height), Duration::ZERO, &mut segmenter)
}
```

`Pipeline::process` takes the segmenter per call. It should match the pipeline's level (`Square` for `Level::Full`, `Landscape` for `Level::Light`), but any shape works.

## With `Effects`: `Effects::with_segmenters`

`Effects::with_segmenters` keeps everything `Effects` does (the quality level, the load monitor, a new pipeline when the frame size changes) and takes your segmenters instead of the bundled ones. The closure is called once per `ModelShape`, when that shape is first needed:

```rust
use std::time::Duration;
use bgmatte::{Background, Config, Effects, Frame, ModelShape, Segmenter};

struct Everyone(ModelShape);

impl Segmenter for Everyone {
    fn shape(&self) -> ModelShape {
        self.0
    }

    fn segment(&mut self, _: &[f32], _: Duration, mask: &mut [f32]) -> Result<(), bgmatte::Error> {
        mask.fill(1.0);
        Ok(())
    }
}

fn run(nv12: &mut [u8], width: u32, height: u32) -> Result<(), bgmatte::Error> {
    let config = Config::new(30, Background::Blur { strength: 60 });
    let mut effects = Effects::with_segmenters(config, |shape| {
        Ok(Box::new(Everyone(shape)) as Box<dyn Segmenter>)
    });
    effects.process(Frame::nv12(nv12, width, height), Duration::ZERO)
}
```

If the closure returns `Error::Unavailable`, the effect is turned off for good and `Stats::unavailable` says why. Other errors are returned from `process` and tried again on the next frame.

To build without ONNX Runtime and the bundled models, see [[Cargo Features|Cargo-Features]].
