# Check a signing certificate

Before you sign apps, confirm your **.p12** certificate and **.mobileprovision** profile are valid and not expired or revoked.

## In ASign

1. Open **Settings → Certificates**.
2. Import your `.p12` and profile if you have not already.
3. ASign shows status such as **valid**, **expired**, or **revoked** before you sign.

Sign only when the certificate is healthy; revoked certificates will fail at install time.

## On the website (when deployed)

1. Open `https://YOUR_SITE/tools`.
2. Use **Certificate** to upload or inspect your certificate (follow the on-page instructions).
3. Use the result to decide whether to sign now or renew with your provider.

## What to watch for

| Status | Meaning |
| --- | --- |
| Valid | Usually OK to sign |
| Expired | Renew the certificate with your provider |
| Revoked | Do not use; Apple has invalidated this certificate |

## Good practice

- Keep backups of your certificate in a safe place you control.
- Never post `.p12` passwords, private keys, or full certificate files in GitHub Issues or public chats.
- Use certificates only for apps you are permitted to sign.

OCSP / revocation checks help you avoid signing with a dead certificate; they do not replace your provider’s terms of use.