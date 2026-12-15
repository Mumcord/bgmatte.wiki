# Quality and Performance

## Quality settings and levels

The pipeline runs at one of two `Level`s:

| Level | What it does |
| --- | --- |
| `Level::Full` | Square model (256×256) on every frame, guided-filter edges, light wrap for images, finer blur |
| `Level::Light` | Landscape model (256×144) at 15 fps with its mask reused in between, simpler edges, coarser blur: about half the work |

The user's `Quality` setting picks the level:

| Setting | Behaviour |
| --- | --- |
| `Quality::Auto` (default) | Measures the full level on the first frames and keeps it if it fits the frame budget (60 % of the frame interval, 20 ms at 30 fps). Steps down to Light after 3 s over budget or on battery, and back up after 30 s under budget on mains power, but only if the first measurement showed that the full level fits. On battery it starts at Light. |
| `Quality::Best` | Always `Level::Full` |
| `Quality::Light` | Always `Level::Light` |

With `Effects`, set it in `Config::quality` or later with `Effects::set_quality` (Auto then measures again). Tell `Effects` about the power state with `set_on_battery`; reading it can be slow, so it is left to you (every few seconds is enough).

## `LevelController`

`Effects` uses a `LevelController` to turn measured frame times into a level. If you drive a `Pipeline` yourself, you can use it directly:

- `LevelController::new(quality, fps, on_battery)`
- `record(now, effect_time, on_battery)` after every frame; returns `Some(level)` when the level changed
- `level()`, `budget()`, `median()` (median over the last 15 frames), `load()` (`Load::Low`, `Medium` or `High`), `too_busy()` (the effect can't even hold 15 fps)

```rust
use std::time::{Duration, Instant};
use bgmatte::{Background, Frame, Level, LevelController, ModelShape, OnnxSegmenter, Pipeline, Quality};

struct Camera {
    pipeline: Pipeline,
    controller: LevelController,
    full: OnnxSegmenter,
    light: OnnxSegmenter,
}

impl Camera {
    fn new(width: u32, height: u32) -> Result<Self, bgmatte::Error> {
        let controller = LevelController::new(Quality::Auto, 30, false);
        let mut pipeline = Pipeline::new(width, height, Background::Blur { strength: 60 })?;
        pipeline.set_level(controller.level());
        Ok(Self {
            pipeline,
            controller,
            full: OnnxSegmenter::new(ModelShape::Square)?,
            light: OnnxSegmenter::new(ModelShape::Landscape)?,
        })
    }

    fn frame(&mut self, nv12: &mut [u8], timestamp: Duration) -> Result<(), bgmatte::Error> {
        let (width, height) = self.pipeline.size();
        let segmenter = match self.controller.level() {
            Level::Full => &mut self.full,
            Level::Light => &mut self.light,
        };
        let started = Instant::now();
        self.pipeline.process(Frame::nv12(nv12, width, height), timestamp, segmenter)?;
        if let Some(level) = self.controller.record(Instant::now(), started.elapsed(), false) {
            self.pipeline.set_level(level);
        }
        Ok(())
    }
}
```

(`Effects` creates each model only when it is first needed; this sketch loads both up front.)

## No allocation per frame

A `Pipeline` allocates all its buffers for one frame size up front. `Pipeline::process` then allocates nothing, except once on the first frame of a new model shape or of an RGB(A) format. The repository has a test for this (`tests/no_alloc.rs`). `Effects` makes a new pipeline when the frame size changes and creates the models when they are first needed; after that, processing a frame allocates nothing either.

Changing the background with `set_background` prepares it once (an image is scaled to the frame then), not per frame.

## `reset_history` after discontinuities

The pipeline keeps history from frame to frame: temporal smoothing, and at the light level the time of the last model run. Call `Pipeline::reset_history()` when the stream jumps, for example after a camera restart, a seek or a long pause. It discards the smoothing and forces a model run on the next frame, even at `Level::Light`; the level, the prepared background and the buffers are kept. `set_level` does the same when the level really changes, because the two models disagree slightly. (Added in 0.2; thanks to @chriexpe for the contribution, [#4](https://github.com/Mumcord/bgmatte/pull/4).)

## Measuring: the `bench` example

```sh
ORT_DYLIB_PATH=/path/to/libonnxruntime.so cargo run --release --example bench -- [photo]
```

It processes 1280×720 frames for each level and background and prints the median and 90th percentile per case and the model's share. Without a photo it uses a synthetic picture, which the model may not see as a person, so the edge work can be missing; pass a 16:9 photo of a person for realistic numbers.

Median time per 1280×720 frame on an AMD Ryzen 7 5800X3D (one core for the model), ONNX Runtime 1.23.2 on Linux, from the README:

| Case | Median | Model share |
| --- | --- | --- |
| Full level, blur | 8.3 ms | 3.5 ms |
| Full level, image | 6.5 ms | 3.5 ms |
| Light level, blur | 4.7 ms | 0.8 ms |
| Light level, image | 2.9 ms | 0.8 ms |
| Full level, blur, RGBA frame | 16.3 ms | 3.5 ms |

Most work happens at quarter resolution; only the final blend touches every pixel. RGB and RGBA frames cost more than NV12 because of the colour conversion in both directions. The models run on one CPU thread; GPU execution providers are not used yet.

Timing reports with your CPU and operating system are welcome in an [issue](https://github.com/Mumcord/bgmatte/issues).
