# Frame Formats and Color

## Pixel formats

A `Frame` is a mutable pixel buffer with its width, height and `PixelFormat`. Make one with `Frame::nv12`, `Frame::rgb`, `Frame::rgba` or `Frame::new(data, width, height, format)`.

| Format | Layout | How it is processed |
| --- | --- | --- |
| `Nv12` | Full-resolution Y plane, then interleaved U/V at half resolution | In place, no conversion |
| `Rgb` | 3 bytes per pixel | Converted to NV12, processed, changed pixels converted back |
| `Rgba` | 4 bytes per pixel | Like RGB; the alpha channel is left untouched |

Rules for every format:

- 8 bits per channel, rows tightly packed (no padding at the row ends).
- Both sides at least 64 pixels and divisible by 8. `Pipeline::supports(width, height)` checks this; other sizes give `Error::UnsupportedSize`.
- The buffer may be longer than needed (extra bytes are ignored). A shorter one gives `Error::FrameSize`. `PixelFormat::frame_len(width, height)` returns the size needed.
- Pixels the effect does not change (the person) keep their exact values.

NV12 is the fastest: RGB and RGBA frames cost about twice as much because of the colour conversion in both directions. If your camera or encoder already uses NV12, pass it as it is.

## YUV encodings: BT.601 and BT.709, limited and full range

NV12 bytes only mean a colour together with a matrix and a range. `YuvEncoding` names the four supported combinations:

| `YuvEncoding` | Matrix | Range |
| --- | --- | --- |
| `Bt601Limited` (default) | BT.601 | limited: Y 16..=235, chroma 16..=240 ("TV", "studio", "video" or "MPEG" range) |
| `Bt601Full` | BT.601 | full: 0..=255 ("PC" or "JPEG" range) |
| `Bt709Limited` | BT.709 | limited |
| `Bt709Full` | BT.709 | full |

Most webcams deliver BT.601 limited range at small sizes; HD cameras and encoders often negotiate BT.709.

- `Effects::set_encoding(encoding)` tells the effect the encoding of the following frames. Call it once the camera format is negotiated and again when it changes, for example after a camera switch. A different encoding takes effect with the next frame and starts the temporal history afresh (the smoothed mask of the old frames is dropped); setting the same encoding again changes nothing. `Effects::encoding()` returns it. Without `set_encoding`, `Effects` reads NV12 as BT.601 limited range.
- `Pipeline::new(width, height, background)` reads NV12 as BT.601 limited range; `Pipeline::with_encoding(width, height, background, encoding)` reads it in the encoding you give. `Pipeline::encoding()` returns it.

Either way the effect works on the frame's own Y, U and V planes, converts to RGB only at the model's small input size, and encodes a background image once, when it is set, all with the same matrix.

Only the matrix and the range are handled. Transfer function and colour primaries are not converted.

With `Effects`:

```rust
use std::time::Duration;
use bgmatte::{Background, Config, Effects, Frame, YuvEncoding};

fn main() -> Result<(), bgmatte::Error> {
    let mut effects = Effects::new(Config::new(30, Background::Blur { strength: 60 }));
    // The camera and the encoder negotiated BT.709 limited range.
    effects.set_encoding(YuvEncoding::Bt709Limited);

    let (width, height) = (1280, 720);
    let mut nv12 = vec![0u8; width * height * 3 / 2];
    effects.process(Frame::nv12(&mut nv12, width as u32, height as u32), Duration::ZERO)?;

    // After a camera switch, the new camera delivers BT.601 full range.
    effects.set_encoding(YuvEncoding::Bt601Full);
    Ok(())
}
```

`Effects::reset_history()` drops the temporal history without changing the encoding, for other discontinuities (a jump in the timestamps, a camera restarted with the same format).

With a `Pipeline` of your own:

```rust
use std::time::Duration;
use bgmatte::{Background, Frame, ModelShape, OnnxSegmenter, Pipeline, YuvEncoding};

fn blur_bt709(nv12: &mut [u8], width: u32, height: u32) -> Result<(), bgmatte::Error> {
    // The camera and the encoder negotiated BT.709 limited range.
    let mut pipeline = Pipeline::with_encoding(
        width,
        height,
        Background::Blur { strength: 60 },
        YuvEncoding::Bt709Limited,
    )?;
    let mut segmenter = OnnxSegmenter::new(ModelShape::Square)?;
    pipeline.process(Frame::nv12(nv12, width, height), Duration::ZERO, &mut segmenter)
}
```

(In a real program, create the pipeline and the segmenter once and call `process` for every frame.)

### Which one to use

**Use the encoding the camera and the encoder negotiated.** Then the model sees the right colours, background images keep theirs, and no frame has to be converted.

- NV12 frames in BT.601 limited range: nothing to do (`Effects` as it is, or `Pipeline::new`).
- NV12 frames in BT.709 or in full range: `Effects::set_encoding`, or `Pipeline::with_encoding`, with the matching `YuvEncoding`.
- Treating BT.709 or full-range bytes as BT.601 limited range does not fail, but the model gets the wrong RGB and background images come out in the wrong colours.
- RGB and RGBA frames are converted with the pipeline's encoding on the way in and out, so for them the choice only affects rounding.

### Measured benefit

The option was added to `Pipeline` in 0.3 and to `Effects` in the next release, on the idea of @chriexpe ([#6](https://github.com/Mumcord/bgmatte/issues/6)). Before, an application whose camera and encoder negotiated BT.709 had to convert every whole frame to BT.601 and back to get correct colours. In a downstream 720p30 NV12 blur test reported in that issue (another segmentation backend, short runs on a development machine, inference included, encoding excluded), processing times in ms were:

| Path | Median | p95 | p99 |
| --- | ---: | ---: | ---: |
| Convert to BT.601 and back | 17.72 | 20.03 | 21.62 |
| Native BT.709 | 8.79 | 10.36 | 10.81 |

Using the negotiated encoding directly about halved the time per frame in that test. These are short application measurements, sensitive to host load; your numbers will differ.
