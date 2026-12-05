# Sway HDR on the OMEN Transcend 14

## Summary

Sway initially reported HDR unsupported on the laptop's internal Samsung
eDP-1 OLED panel, even though its EDID contains HDR capabilities. The blocker
was Arch's `libdisplay-info` 0.3.0 parser: it did not expose BT.2020/PQ
capabilities stored in a CTA-861 data block nested inside the panel's
DisplayID 2.0 extension. wlroots 0.20.2 uses those parser results to decide
whether Sway can enable HDR. A local `libdisplay-info` 0.3.0-2 package with
the upstream DisplayID 2.0 CTA parsing backport and a 0.3.0 compatibility
patch fixed the parser. Its 66 tests passed, including the HDR regression
fixture; it also recognized PQ and BT.2020 in the laptop panel's EDID. After
the package was installed, and after restarting Sway, the `eDP-1` now reports
`"hdr": true`. This confirms HDR capability is detected; it does not by itself
confirm HDR is currently enabled.

## Details

### System and initial symptoms

- Laptop: HP OMEN Transcend 14, product number 8X1H0AV.
- Internal output: `eDP-1`, reported by EDID as Samsung Display Corp. `0x4197`,
  with 2880x1800 modes up to 120 Hz.
- Sway: 1.12; wlroots: 0.20.2; original Arch `libdisplay-info`: 0.3.0-1.
- The internal output reported `HDR: unsupported`. A connected Philips
  `PHL 328E1` external monitor is SDR-only and is not evidence about the
  laptop's internal panel.
- The Sway Wayland session entry was configured to launch with
  `WLR_RENDERER=vulkan`. An attempted nested-shell debug launcher prevented
  login and had to be reverted from rescue media. Do not reuse that launcher
  form. Vulkan was not the underlying HDR blocker.
- DRM diagnostics showed the Intel i915-connected internal panel supports a
  10-bit maximum and exposes HDR metadata and color-space properties. The
  panel EDID advertises BT.2020 RGB and SMPTE ST 2084/PQ in its nested CTA
  block.

### Root cause

Sway's output capability check failed with:

```text
Cannot enable HDR on output eDP-1: BT2020 primaries not supported by output
```

The check rejected BT.2020 before reaching its later HDR metadata and
renderer checks. The original `libdisplay-info` 0.3.0 parser did not surface
CTA-861 data nested in a DisplayID 2.0 extension, so wlroots 0.20.2 saw
BT.2020/PQ support as absent. The EDID contained the data; this was a parsing
gap, not evidence that the panel itself lacked HDR capability. The unrelated
Philips monitor remained SDR-only.

### Local package and implementation

The repository includes a local Arch package recipe at
[`local-packages/libdisplay-info/PKGBUILD`](./local-packages/libdisplay-info/PKGBUILD)
and two patches:

- [`displayid2-cta-hdr.patch`](./local-packages/libdisplay-info/displayid2-cta-hdr.patch)
  backports upstream DisplayID 2.0 data-block and nested CTA parsing, as well
  as the Samsung OLED Asus UX3405 HDR regression fixture.
- [`libdisplay-info-0.3-cta-api.patch`](./local-packages/libdisplay-info/libdisplay-info-0.3-cta-api.patch)
  adapts the upstream parser changes to 0.3.0's private CTA structures and
  exposes internal wrappers for parsing and destroying CTA data blocks.

The result is package version 0.3.0-2, built against the official 0.3.0
release source. It retains `libdisplay-info.so.3`, the SONAME required by
installed wlroots, so wlroots did not need rebuilding. The Arch source
checksum passed; makepkg also reported that the release-signing key had
expired, despite the signature verification itself passing.

### Build investigation and validation

- The first package build appeared successful but did not include the
  backported fixture or code. `git apply` had treated the extracted source
  directory as part of the surrounding repository and skipped the patch.
  Setting `GIT_CEILING_DIRECTORIES` to the package source directory made the
  patches apply to the intended source tree.
- Once the main upstream patch applied, compilation exposed that the newer
  parser code expected private CTA APIs and structures absent from 0.3.0. The
  compatibility patch addressed that mismatch.
- A fresh package build completed and all 66 tests passed, including both
  `decode-asus-ux3405` and `print-asus-ux3405`.
- Running the built parser with the patched library against the laptop's
  internal panel EDID reported `PQ=yes` and `signal colorimetry:
  BT2020_RGB`.
- The package artifact was installed only after the user approved it. The
  installed version was verified as `libdisplay-info 0.3.0-2`.
- After the user restarted Sway, this command returned `"hdr": true` for
  `eDP-1`:

  ```sh
  swaymsg -t get_outputs | jq '.[] | select(.name=="eDP-1") | .features'
  ```

### Using and maintaining the result

HDR capability is detected on the internal panel. To request that Sway turn
it on:

```sh
swaymsg 'output eDP-1 hdr on'
```

See [`local-packages/libdisplay-info/README.md`](./local-packages/libdisplay-info/README.md)
for local build and installation instructions. Rebuild the local package
after a system `libdisplay-info` update if the backport is to remain in use;
the repository recipe targets 0.3.0 and is not a general replacement for
future upstream releases.
