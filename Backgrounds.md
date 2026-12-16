# Backgrounds

`Background` says what goes behind the person:

| Variant | Effect |
| --- | --- |
| `Background::None` | No effect: the model is skipped and frames pass unchanged |
| `Background::Blur { strength }` | Blur the background |
| `Background::Image(Arc<BackgroundImage>)` | Replace the background with a picture |

Set it in `Config` or `Pipeline::new`, and change it while frames keep coming with `Effects::set_background` or `Pipeline::set_background`. The change takes effect with the next frame.

## Blur strength 0–100

`strength` is a `u8` from 0 to 100; larger values count as 100.

- **0** leaves the background sharp (the background as it is).
- Up to **25**, a light blur fades in over the sharp picture.
- Above 25 it gives way to the strong blur, which is reached at **100**.

Since 0.2, strength 0 really means sharp. In 0.1, 0 was already the light blur (about 6 px at 720p, twice that at the light level). Thanks to @chriexpe for the fix ([#7](https://github.com/Mumcord/bgmatte/pull/7)).

The light level uses a coarser blur than the full level (see [[Quality and Performance|Quality-and-Performance]]).

## Background images

`BackgroundImage` holds a decoded picture at its own size. When a pipeline is set up for a frame size, the picture is scaled and cropped to cover the frame (no letterboxing). At the full level, a light wrap lets the background's colour touch the person's edge.

- `BackgroundImage::open(path)` reads and decodes a PNG, JPEG or WebP file.
- `BackgroundImage::decode(bytes)` decodes PNG, JPEG or WebP bytes.
- `BackgroundImage::from_rgb(rgb)` wraps an already decoded `image::RgbImage`.

`Background::Image` takes an `Arc`, so switching between a few pictures does not decode them again:

```rust
use std::sync::Arc;
use bgmatte::{Background, BackgroundImage, Effects};

fn use_beach(effects: &mut Effects) -> Result<(), bgmatte::Error> {
    let beach = Arc::new(BackgroundImage::open("beach.jpg")?);
    effects.set_background(Background::Image(Arc::clone(&beach)));
    Ok(())
}

fn back_to_blur(effects: &mut Effects) {
    effects.set_background(Background::Blur { strength: 0 }); // sharp
}
```

### Untrusted files and size limits

Background pictures usually come from users, so bgmatte treats them as untrusted files. `decode` and `open` refuse:

- pictures larger than 8192 pixels on a side,
- pictures whose decoding would need more than 256 MiB of memory.

A refused or broken file gives `Error::Image` with the reason; nothing is changed. Decoding happens when you call `open` or `decode`, not per frame, so do it outside the frame loop (for example when the user picks a picture). `from_rgb` skips these checks, because the picture is already decoded.

With NV12 frames in another encoding than BT.601 limited range, set it with `Effects::set_encoding` (or make the pipeline with `Pipeline::with_encoding`) so the image keeps its colours (see [[Frame Formats and Color|Frame-Formats-and-Color]]).
