# Unofficial Manjaro Netinstall

This repository hosts an unofficial community build of Manjaro created in
response to feedback about the large installation image size. Based on
Manjaro's stable branch, it uses the Calamares network installation module
to download packages during setup.

> **Disclaimer:** This is an independent community project and is not
> affiliated with, endorsed by, or supported by the official Manjaro team.

## Status

Although it works as intended, this is a **beta version**. It has been tested
on virtual machines and physical hardware without issues. Further testing
across different setups is welcome.

## Features

- **Smaller initial download:** Packages are fetched during installation.
- **Kernel options:** Choose an installation image with Linux 6.18 or 7.3.

## Requirements and installation time

- An active internet connection is required throughout installation.
- Testing took around 10 minutes from download to completed installation.
  Time will vary depending on hardware and internet bandwidth.

## Download

Download an installation image from the
[Releases](https://github.com/libertypo/Manjaro-Netinstall/releases) page.

## Feedback and issues

To report a bug or share how the installer performed on your hardware, open
an [issue](https://github.com/libertypo/Manjaro-Netinstall/issues). Please
describe issues in as much detail as possible to help us resolve them quickly.

## License

This project's own work is licensed under [GPL-3.0-only](LICENSE). Software
included in the installation images is subject to its own licenses.
