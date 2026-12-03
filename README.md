# initramfs-audio: ALSA audio support for Debian and Ubuntu initramfs images

## Description

`initramfs-audio` is a Debian package that provides generic ALSA sound support
during the early stages of the Debian or Ubuntu boot process. It copies the
required ALSA tools and data files, selected sound-related kernel modules, and
associated firmware into the initramfs so that audio playback can work before
the real root filesystem is mounted.

The package provides the low-level ALSA layer only. It does not implement
Plymouth-specific playback or select a boot sound.

Package installation and image creation have been tested with Debian Jessie
and later releases and with Ubuntu Trusty and later releases. The package is
expected to remain compatible with later Debian and Ubuntu systems that use
`initramfs-tools` and ALSA.

Audio playback has been tested in QEMU, VirtualBox, and on physical hardware.
Actual hardware support still depends on the available kernel modules,
firmware, ALSA configuration, and mixer controls.

## Installation

Run the administrative commands in this guide from a root shell.

Download the Debian package and install it with:

```bash
apt-get install ./initramfs-audio_1.2_all.deb
```

The package updates existing initramfs images automatically during
installation. After changing the configuration later, rebuild them with:

```bash
update-initramfs -u -k all
```

Add `-v` if you need verbose output while diagnosing which files and modules
are included.

## Audio Configuration

The package uses two configuration files:

- `/etc/initramfs-audio/initramfs.conf` controls which sound modules are added.
- `/etc/initramfs-audio/modules.conf` lists modules used by `AUDIO=list`.

The `AUDIO` setting supports these values:

- `all` adds every sound module below `/lib/modules/*/kernel/sound/`. This is
  the default and maximizes hardware compatibility at the cost of a larger
  initramfs.
- `loaded` adds the sound modules currently loaded by the running system.
- `list` adds the sound modules named in `modules.conf`. Other module types are
  rejected.
- `none` does not add sound modules.

The configuration also supports optional mixer values:

- `MASTER_VOLUME` sets the initial volume of the `Master` control.
- `PCM_VOLUME` sets the initial volume of common playback controls such as
  `PCM`, `Speaker`, `Headphone`, and `Front`.

Example:

```text
AUDIO=all
MASTER_VOLUME=90%
PCM_VOLUME=75%
```

### Playback Device Selection

The `AUDIO_DEVICE` setting controls which ALSA playback device applications
should use:

- `auto` automatically prefers a USB playback device, then a connected analog
  headphone or headset jack, then a connected HDMI or DisplayPort output.
- `default` always uses ALSA's default playback device.
- Any other value is returned unchanged as an explicit ALSA device name, for
  example `sysdefault:CARD=PCH` or `plughw:0,3`.

The default is `auto`. The selected device can be inspected with:

```bash
initramfs-audio-select-device
```

Applications built on top of `initramfs-audio`, such as `plymouth-sound`, can
use this helper instead of implementing their own hardware-selection logic.

## Optional ALSA Override

To override ALSA's default device selection, create `/etc/asound.conf`. The
hook copies this file into the initramfs when it exists. Otherwise playback
uses the normal ALSA default-device behavior.

## Testing

First verify ALSA playback in the fully booted system:

```bash
speaker-test -c 2
```

or:

```bash
aplay /usr/share/sounds/alsa/Front_Left.wav
```

The same commands can be used from an initramfs shell after rebuilding the
initramfs and rebooting. Successful playback confirms that the low-level ALSA
path works in that environment.

For a complete overview, run the diagnostic helper on the fully booted target
system:

```bash
initramfs-audio-diagnose
```

It shows ALSA cards and playback devices, jack states, connected display
outputs, the selected playback device, and the associated kernel drivers. For
available devices, it prints a directly usable `AUDIO_DEVICE=...`
configuration value. Explicitly disconnected HDMI or DisplayPort devices
remain visible in the table but do not receive an override recommendation.
Devices whose connection state cannot be determined are marked as `unknown`
and likewise receive no override. The device or card selected by the current
`AUDIO_DEVICE` setting is marked with an asterisk.

`AUDIO_DEVICE=auto` detects a connected output when possible, while
`AUDIO_DEVICE=default` leaves device selection to ALSA or the desktop sound
server.

The report highlights drivers outside the kernel's sound directory. Drivers
already listed in the initramfs-tools module configuration are confirmed in
green; missing drivers are printed in yellow as suggested
`/etc/initramfs-tools/modules` entries. These may be needed for audio during
early boot even though playback already works in the fully booted system.

If the update reports missing firmware for a selected sound module, verify
whether the target hardware needs that file. The hook copies uncompressed,
XZ-compressed, and Zstandard-compressed firmware reported by `modinfo` when it
is available.

## Troubleshooting

If playback works after the full system has booted but not in the initramfs,
compare the detected hardware and loaded drivers in both environments:

```bash
cat /proc/asound/cards
aplay -l
amixer controls
lsmod
lspci -k
dmesg
```

Some audio paths depend on a driver outside the kernel's sound directory. For
example, HDMI audio provided by `snd_hda_intel` on Intel graphics hardware may
also require the `i915` graphics driver and its firmware. Kernel module
metadata does not necessarily describe these runtime component dependencies,
so `initramfs-audio` cannot always discover them automatically.

Loading a graphics driver from the initramfs can briefly retrain the HDMI
link. Some televisions consequently show a short input or signal-detected
notification during boot. This is harmless but may be unavoidable when HDMI
audio is required before the real root filesystem is mounted.

Additional drivers can be added through `/etc/initramfs-tools/modules`:

```text
i915
```

Rebuild the initramfs afterward and check again. If several usable outputs are
present, set `AUDIO_DEVICE` explicitly in
`/etc/initramfs-audio/initramfs.conf` to bypass automatic selection.

## Related Projects

- [plymouth-sound](https://github.com/m4dm4x1337/plymouth-sound) uses
  `initramfs-audio` to play a configurable sound during early boot.
- [Debian/Ubuntu Encrypted Image Builder](https://github.com/m4dm4x1337/debian-ubuntu-encrypted-image-builder)
  builds portable encrypted Debian and Ubuntu disk images and can install
  `initramfs-audio` automatically.

## Contributing

Contributions are welcome. Feel free to fork the repository and submit pull
requests.

## License

This project is licensed under the GNU General Public License version 3 or
later. See [COPYING](COPYING) for the complete license text.

## Author

The `initramfs-audio` Debian package was created by m4dm4x1337.

## Donations 🥺

❤️ Please donate ❤️

![QR code for donations](https://raw.githubusercontent.com/m4dm4x1337/tor-router-gnome/master/tor-router-gnome/usr/share/pixmaps/tor-router-gnome-donation.png)

This project is open source and maintained in the author's spare time. If it is
useful to you, please consider supporting its continued development with a
donation. Thank you!

[bitcoin:bc1q9ha0l0tt7dghcpgext8jppejandefeshcukpxx](bitcoin:bc1q9ha0l0tt7dghcpgext8jppejandefeshcukpxx)
