# homebrew-apksim

Homebrew tap for [apksim](https://apksim.dev/), an open-source Android simulator: it runs unmodified Android APKs on an Apple Silicon Mac as one process, with no emulator or VM.

```bash
brew tap aglose/apksim
brew trust aglose/apksim    # Homebrew 7 loads casks only from taps you trust
brew install apksim
apksim app.apk
```

- [Quick start](https://apksim.dev/latest/quickstart/): run an APK, drive it from a script or `adb`, run its instrumented tests
- [Installation](https://apksim.dev/latest/installation/): the install script, switching releases, what a release puts on your machine
- [Run Android UI tests in Docker](https://apksim.dev/latest/linux-and-docker/): the headless Linux image for CI
- [Limitations](https://apksim.dev/latest/limitations/): what is real and what is simulated
- Source, issues and releases: [github.com/aglose/apksim](https://github.com/aglose/apksim)

`Casks/apksim.rb` is written by apksim's release workflow each time a release is published; don't edit it here.
