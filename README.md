# TwinDesk APT repository

[TwinDesk](https://github.com/InukaAsith/TwinDesk) for Debian, Ubuntu, Linux Mint, Pop!_OS and other
apt-based distributions. Once added, `apt upgrade` keeps TwinDesk up to date.

```sh
sudo install -d -m 0755 /etc/apt/keyrings
curl -fsSL https://inukaasith.github.io/twindesk-apt/twindesk.gpg | sudo tee /etc/apt/keyrings/twindesk.gpg > /dev/null
echo "deb [signed-by=/etc/apt/keyrings/twindesk.gpg] https://inukaasith.github.io/twindesk-apt stable main" | sudo tee /etc/apt/sources.list.d/twindesk.list
sudo apt update
sudo apt install twindesk
```

To install the FullKVM edition instead, run `sudo apt install twindesk-fullkvm`. It replaces the
standard `twindesk` package.

To remove it: `sudo apt remove twindesk`, then delete `/etc/apt/sources.list.d/twindesk.list` and
`/etc/apt/keyrings/twindesk.gpg`.

Signing key: `257C 10FF 3E45 7783 ADF4  3601 6BC8 9391 983A 083E` (TwinDesk packages).

## How it works

Nothing is stored here but this page, the public key and the workflow.
[publish.yml](.github/workflows/publish.yml) checks TwinDesk's latest release every 3 hours, downloads
its `.deb` files, indexes and signs them, and publishes the result to GitHub Pages.
