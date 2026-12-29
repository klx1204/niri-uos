# niri-uos

Builds niri for UOS 20 arm64 (glibc 2.28) on GitHub Actions, in a Debian 10
(buster) arm64 container, and packages an installable `.deb`.

The `.deb` bundles the newer runtime libraries UOS 20 lacks
(`libinput`, `libevdev`, `libseat`, `libdisplay-info`) under `/opt/niri`;
it does not replace any system library, driver, or the EGL/GBM symlinks.

Run the `UOS 20 arm64 deb` workflow via **Actions → Run workflow**, pick a
niri ref (default `v26.04`), then download the artifact `niri-uos-arm64-*`.
