# Local libdisplay-info backport

This package backports upstream DisplayID 2.0 CTA-861 parsing to Arch's
`libdisplay-info` 0.3.0 release. It preserves the library's existing SONAME, so
wlroots does not need to be rebuilt.

Build and run the package tests:

```sh
makepkg -C
```

Review the resulting package before installing it with `sudo pacman -U
libdisplay-info-0.3.0-2-*.pkg.tar.zst`. Restart Sway, then check that the
internal panel advertises HDR support:

```sh
swaymsg -t get_outputs | jq '.[] | select(.name=="eDP-1") | .features'
```

The internal panel has been verified to report `"hdr": true` with this
backport. Enable HDR with:

```sh
swaymsg 'output eDP-1 hdr on'
```

The external Philips monitor used during testing is SDR-only; do not use its
HDR status to assess the internal panel.
