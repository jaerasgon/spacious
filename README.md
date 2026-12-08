<p align="center"><img src="docs/icon.png" width="128" height="128" alt="Spacious icon: a square split into a quadtree, one quarter in blue"></p>

<h1 align="center">Spacious</h1>

<p align="center"><b>See what's taking up your disk.</b> A fast, live treemap for macOS.</p>

<p align="center">
  <a href="https://github.com/jaerasgon/spacious/releases/latest"><b>Download</b></a>
  ·
  <a href="https://ko-fi.com/jaerasgon"><img src="https://ko-fi.com/img/githubbutton_sm.svg" alt="Support me on Ko-fi" height="28" align="center"></a>
</p>

![Spacious showing a color-coded disk usage treemap for a sample media library](docs/screenshot.png)

## Install

Requires macOS 11 or later. Unzip the download and move Spacious to Applications.
macOS may ask for confirmation on first launch.

## Build from source

You need Rust (1.88 or later) and Xcode's command line tools.

```bash
git clone https://github.com/jaerasgon/spacious.git
cd spacious
cargo run --release -- ~/Downloads
```

`./bundle.sh` builds `dist/Spacious.app` as a universal app. Set `SIGN_ID` to your
Developer ID to sign it, and `NOTARY_PROFILE` to notarize it; the script explains both.
`cargo test` runs the tests, including one that checks live updates against real macOS
file events.

## Support Spacious

Spacious is free and will stay free. If it's useful to you and you'd like to help me keep
building it, you can leave a tip on [Ko-fi](https://ko-fi.com/jaerasgon). Feedback and bug
reports help just as much.

<a href="https://ko-fi.com/jaerasgon"><img src="https://ko-fi.com/img/githubbutton_sm.svg" alt="Support me on Ko-fi"></a>

## Licence

[MIT](LICENSE). Inter and JetBrains Mono are included under the SIL Open Font License
([Inter](assets/fonts/OFL-Inter.txt), [JetBrains Mono](assets/fonts/OFL-JetBrainsMono.txt)).
