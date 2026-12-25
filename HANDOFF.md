# Handoff — publish this folder to GitHub

This directory is ready at:

`/Users/apple/Desktop/ASign-public`

It contains **no app source code** and **no IPA in git** (see `.gitignore`).

The GitHub remote is already set:

`https://github.com/lemonniujiang/ASign`

## 1. GitHub repository

The public repository already exists:

- URL: https://github.com/lemonniujiang/ASign
- Default branch: `main`
- Current remote content: `LICENSE` (MIT, from GitHub’s initial commit)

Public docs in this folder already point at `lemonniujiang/ASign`.

## 2. Install GitHub CLI (optional but easier)

```bash
# macOS — if you use Homebrew
brew install gh
gh auth login
```

Without `gh`, use the web UI and git over HTTPS.

## 3. Push this folder

```bash
cd /Users/apple/Desktop/ASign-public
git add -A
git status   # confirm: no .ipa, no .p12, no keys
git commit -m "Add official ASign download and documentation pages."
git pull --rebase origin main
git push -u origin main
```

## 4. Configure GitHub About

- **Website**: your live install URL (`https://YOUR_SITE` or Netlify URL)
- **Topics**: `ios`, `ipa`, `sideload`, `codesign`, `altstore`, `ipasigner`
- Pin README; enable Issues

## 5. Create release v1.0.0

1. **Releases → Draft a new release**
2. Tag: `v1.0.0` (target `main`)
3. Title: `ASign 1.0.0`
4. Attach file from local build output (not committed to git):

   `/Users/apple/Desktop/ASign-public/releases/ASign-1.0.0.ipa`

5. Paste release notes (below)
6. Publish

### Suggested release notes (English)

```markdown
## ASign 1.0.0

Sign and install apps on iPhone and iPad — on device.

### Download
- **ASign-1.0.0.ipa** (attached) — ~28.8 MB
- SHA-256: `4d141e0cf7e82a387ee0e5451146e8e0a78cdc84d623284648bba9cb020e556d`
- Requires iOS 16.0+

### Highlights
- Built-in ASign catalog source
- Sources, apps, signing, files, Wi-Fi transfer, Telegram file import
- Certificate checks and UDID tools
- Multi-language app UI

### Verify
See [RELEASE.md](https://github.com/lemonniujiang/ASign/blob/main/RELEASE.md) on the default branch.

### Support
- Telegram: https://t.me/ASignApp
- Issues: https://github.com/lemonniujiang/ASign/issues

Install only apps and certificates you are allowed to use.
```

## 6. CDN / website notes (checked 2025-12-25)

| URL | Result |
| --- | --- |
| `https://res.asignapp.com/ipa_repo/source.json` | OK — catalog JSON (not the ASign IPA) |
| `https://res.asignapp.com/.../ASign-1.0.0.ipa` | **404** — no public IPA on CDN yet |
| `https://asignapp.com` | Redirects to `/lander` — full installer not on apex yet |
| Netlify build | Current `website/dist` still serves the old `ASign-5.1.ipa`; replace it with `ASign-1.0.0.ipa` before deploy |

**Action:** After Netlify deploy, put that HTTPS URL in README and GitHub About. Optionally upload the same IPA to `res.asignapp.com` later and add the URL to README + RELEASE.md.

## 7. What not to push

Never add from `ASign-prod`:

- `ASign/`, `Vendor/`, Swift sources
- `Mango-repo.json`
- `website/data/keys.json`, any `.p12` / `.mobileprovision`
- Large catalog IPAs

## 8. Already initialized?

`git init` was run in this folder, and `origin` already points at `https://github.com/lemonniujiang/ASign.git`. There is **no local commit yet**. Continue from:

```bash
cd /Users/apple/Desktop/ASign-public
git add -A
git commit -m "Add official ASign download and documentation pages."
git pull --rebase origin main
git push -u origin main
```

Do **not** add `releases/ASign-1.0.0.ipa` to git — attach the IPA only on GitHub Releases.