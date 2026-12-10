# camera-check

Measure webcam frame drops while a browser captures it.

A camera can look fine in a preview and still stutter in calls: Chromium
keeps a near-steady frame counter while the driver throws frames away.
Each discarded frame is logged as
`Dequeued v4l2 buffer contains corrupted data`, so this tool pairs that
journal count with the frame rate the page actually receives.

## Use

```fish
./camera-check --seconds 60                  # default camera, no audio
./camera-check --open helium-work --audio    # browser, with a mic stream
./camera-check --width 1920 --height 1080 --seconds 60
```

Ctrl-C (or `--seconds`) prints a summary. The exit status is non-zero
when frames were dropped, so a script can gate on it.

- `--open` takes a browser command; without it the URL is printed.
- `--camera` and `--mic` take a label substring.
- `--audio` matters: the interesting failure mode needs an audio capture
  stream open at the same time, and a video-only run can look perfect.

## How it works

`camera-check` serves `index.html` on `127.0.0.1`, the page reports frame
counts back over `fetch`, and a thread follows `journalctl -f` for capture
errors. Without journal access it still reports frames and fps.

## Notes

Only the `v4l2` error text is Chromium-specific; the frame counting works
for any browser. Tested on NixOS with a Logitech C920 that dropped frames
only while a mic was open, and a laptop camera that never did.

## License

0BSD - do what you want with it.
