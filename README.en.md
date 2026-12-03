# Live Photo Maker

[简体中文](README.md) · English

**Bring a still photograph to life with a short camera movement.**

Live Photo Maker runs in your browser. Import a photo or video, adjust camera motion, depth effects, sound and image details, and export a moving photo or video when you are happy with the preview.

[Open the app](https://burntroses.github.io/live-photo-maker/) · [Downloads and Mac importer](https://github.com/BurntRoses/live-photo-maker/releases)

## Features

- **Photo to Live:** Simulate handheld movement, push and pull, parallax, focus and motion blur.
- **Video to Live:** Extract a still image and motion segment from a video.
- **Image and sound effects:** Add steam, candlelight or ambient sounds, and replay the preview before exporting.
- **Metadata editing:** Read and edit photo metadata.
- **Local processing:** Photos and videos are processed in the browser. Recognition models and compatible encoders are downloaded as needed.

## Export

| Format | Use |
| --- | --- |
| Android Motion Photo / Huawei format | Transfer the original file; gallery recognition depends on the device and system version. |
| Apple Live Photo | Export a paired JPG and MOV archive. Extract it and import the pair using the Mac importer, then sync to iPhone. |
| MP4 | General-purpose video. |
| GIF | Silent animation. |

The downloadable HTML opens directly in your browser. Bundled sound resources are loaded online, so not all features are available on a first offline launch.

## Development

Node.js 24 and pnpm 11:

```sh
pnpm install --frozen-lockfile
pnpm dev
pnpm build
pnpm preview
```

Build output: `dist/index.html` and `dist/audio/`. The Mac importer requires Xcode Command Line Tools:

```sh
sh tools/macos/build.sh
```

## Opening the Mac importer

The local build uses ad-hoc signing and is not notarized by Apple. If an importer downloaded from this project's release page is blocked, verify its source, then choose **Open Anyway** in System Settings → Privacy & Security, if available.

If the verified importer is installed in Applications, you may remove only its download quarantine attribute:

```sh
xattr -dr com.apple.quarantine "/Applications/Live Photo Importer.app"
```

This does not disable system-wide protection. Download a fresh copy if damage persists, and do not override an explicit malware warning. [Apple Support](https://support.apple.com/en-us/102445).

## License

[GPL-3.0-or-later](LICENSE). See [third-party notices](THIRD_PARTY_NOTICES.md) and [licenses](licenses/) for software and CC0 audio sources.
