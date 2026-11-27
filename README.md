# MD Reader for Android

A dark-themed Markdown reader for Android: math (KaTeX), Mermaid diagrams, GFM tables,
footnotes, task lists and syntax highlighting, in one full-screen WebView. The viewer in
`web/` started as a copy of the [macOS MD Reader](https://github.com/binhphuong-ab/md-reader);
the two apps now live in separate repos and evolve independently.

- Open a `.md` from a file manager (Open with → MD Reader), share a file or text to it, or tap
  the folder button. The folder button opens [Recent Files](https://github.com/binhphuong-ab/recent-files)
  (newest-first, `.md` preselected) when it's installed, else the system picker. The last
  picked file reopens next time.
- The ☰ and folder buttons stay hidden while reading: at the top of the page, a long pull
  slides the page down to reveal them (with a haptic tick). ☰ shows the outline as a drawer;
  Back closes it (or a zoomed diagram) before leaving.
- Selecting text offers just **Copy · Oxford** (the Oxford dictionary app, if installed).

## Build

No Gradle, no AndroidX — plain Java compiled straight with the SDK tools:

```bash
./build.sh              # builds build/MDReader.apk and installs it via adb
./build.sh --no-install
```

Needs the Android SDK (build-tools 35, platform 35), JDK 17 and adb.

## Layout

- `src/…/MainActivity.java`: WebView host, file intents, picker, text-selection menu.
- `web/`: `viewer.html/css/js` renders the Markdown; `web/vendor/` holds pinned copies of
  markdown-it, KaTeX, Mermaid and highlight.js (`tools/vendor.sh` upgrades them).
- `tools/make-android-icon.swift`: draws the adaptive icon at build time.

## License

MIT, see [LICENSE](LICENSE). The bundled libraries in `web/vendor` keep their own licenses.
