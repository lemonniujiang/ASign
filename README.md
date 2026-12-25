<p align="center">
  <img src="assets/icon-readme.png" width="256" height="256" alt="ASign">
</p>

# ASign App

**Sign and install apps on iPhone and iPad — on device. No computer required.**

This repository is **not** an open-source project. It is the official place for **public information**, **release checksums**, and **download links** for ASign. Application source code is not published here.

| | |
| --- | --- |
| Latest version | **1.0.0** (build 1) |
| Requires | **iOS 16.0** or later |
| Telegram | [t.me/ASignApp](https://t.me/ASignApp) |
| Catalog source (JSON) | https://res.asignapp.com/ipa_repo/source.json |

---

## Download

### Option A — GitHub Release (recommended)

1. Open [Releases](https://github.com/lemonniujiang/ASign/releases).
2. Download **ASign-1.0.0.ipa**.
3. Verify SHA-256 against [RELEASE.md](RELEASE.md).
4. Import into your signer or install using your certificate workflow.

> After you create the repo, publish release **v1.0.0** and attach `ASign-1.0.0.ipa`. IPAs are **not** stored in this git tree.

### Option B — Official website install

When your production site serves the full installer (not only a landing page):

- **Install guide**: `https://YOUR_SITE/#install`
- **Direct IPA** (static deploy): `https://YOUR_SITE/ASign-1.0.0.ipa`

`https://asignapp.com` may redirect to a lander until the full site is wired. Use your Netlify (or other) HTTPS URL in links and in the GitHub **About** section until the apex domain is ready.

### Option C — You already have a signer

Download the IPA from Releases, then sign with your own certificate inside ASign or another on-device tool.

---

## What ASign does

- **Sources** — Add AltStore / SideStore / eSign / Scarlet / GBox-style repos; browse the built-in ASign catalog or your own sources.
- **Apps** — Search and filter catalog apps; download, sign, and install with your certificate.
- **Sign** — Manage unsigned, signed, and installed IPAs; rename, change icons, plugins.
- **Files** — Organized folders for packages, downloads, plugins, images, temp, and other files.
- **Wi-Fi transfer** — Upload or download IPAs and files from a browser on the same network.
- **Certificates** — Import and manage signing certificates; check expiry and revocation before signing.
- **Telegram files** — Sign in with your own Telegram account to find `.ipa` and plugin files in your chats (optional).
- **UDID** — Get your device UDID for certificate provisioning (Settings or official install flow).

Full walkthroughs: [docs/](docs/).

---

## Official links

| Resource | URL |
| --- | --- |
| ASign catalog (source JSON) | https://res.asignapp.com/ipa_repo/source.json |
| Catalog icon | https://res.asignapp.com/ipa_repo/asign_icon.png |
| OTA install host (in-app) | https://install.asignapp.com/ |
| UDID profile (in-app) | https://res.asignapp.com/mobileconfig/asign.mobileconfig |
| Telegram channel | https://t.me/ASignApp |
| Repo format docs (web) | `https://YOUR_SITE/docs` |
| Online tools (web) | `https://YOUR_SITE/tools` |

---

## Documentation in this repo

- [Install ASign](docs/install.md)
- [Get your UDID](docs/get-udid.md)
- [Check a certificate](docs/certificate-check.md)
- [Add a software source](docs/sources.md)
- [Release checksums](RELEASE.md)
- [Changelog](CHANGELOG.md)
- [Security — official downloads only](SECURITY.md)

---

## Disclaimer

ASign is an independent tool. It is not made, endorsed, or supported by Apple or Telegram.

You are responsible for only signing and installing applications and using certificates you are allowed to use. This project does not host third-party app IPA files in git; the built-in catalog is served separately on `res.asignapp.com`.

---

## Issues

Use [GitHub Issues](https://github.com/lemonniujiang/ASign/issues) for bugs and feature requests about the **ASign app**. Support questions are also welcome on [Telegram](https://t.me/ASignApp).

---

## Repository topics (suggested)

`ios` `ipa` `sideload` `codesign` `altstore` `ipasigner` `iphone` `ipad`