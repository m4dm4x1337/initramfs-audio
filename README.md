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
apt-get install ./initramfs-audio_1.1_all.deb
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

If the update reports missing firmware for a selected sound module, verify
whether the target hardware needs that file. The hook copies uncompressed,
XZ-compressed, and Zstandard-compressed firmware reported by `modinfo` when it
is available.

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
