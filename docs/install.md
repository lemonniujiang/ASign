# Install ASign on iPhone or iPad

ASign is distributed as an **unsigned IPA**. You install it by signing it with a **developer certificate** you are allowed to use (your own certificate, a provisioning key from your provider, or another workflow you already trust).

## Before you start

- iPhone or iPad on **iOS 16.0** or later
- A signing certificate (`.p12`) and provisioning profile (`.mobileprovision`), **or** a one-time install key from your provider
- Safari for the website install flow (recommended)

## Method 1 — Website install (when live)

When `YOUR_SITE` serves the full installer:

1. On your iPhone, open Safari and go to `https://YOUR_SITE/#install`.
2. Follow the on-screen steps: **UDID** → **profile** → **key or your own certificate** → **Install ASign**.
3. If iOS asks you to trust the developer profile, do so in **Settings → General → VPN & Device Management**.

If the apex domain only shows a landing page, use your deployed HTTPS URL (for example Netlify) until DNS points to the full site.

## Method 2 — Download IPA from GitHub

1. Download **ASign-1.0.0.ipa** from [GitHub Releases](https://github.com/lemonniujiang/ASign/releases).
2. Verify the file with [RELEASE.md](../RELEASE.md).
3. Open the IPA in ASign (if you already have a build) or another on-device signer you use.
4. Sign with your certificate and install.

## Method 3 — Wi-Fi transfer (after ASign is installed)

1. In ASign, open **Settings → Wi-Fi Transfer**.
2. On a computer on the same Wi-Fi, open the address shown in the app.
3. Upload `ASign-1.0.0.ipa` or other files from the browser.

## After install

- Import your certificate under **Settings → Certificates**.
- Add sources under **Sources**, or use the built-in **ASign** catalog.
- Join updates on Telegram: [t.me/ASignApp](https://t.me/ASignApp).

## Troubleshooting

| Problem | What to try |
| --- | --- |
| Profile does not install | Use Safari, not in-app browsers; check internet and try again |
| UDID not showing | Install the downloaded profile in Settings, then return to the install page |
| Certificate “revoked” or “expired” | See [certificate-check.md](certificate-check.md); use a valid certificate |
| Wrong IPA / checksum mismatch | Download only from this GitHub repo Releases or your official site |

You must only install software you have the right to use.