# Add a software source

A source is a catalog address. After you add it, ASign can list the apps in that catalog.

## Built-in source

ASign includes this official catalog:

https://res.asignapp.com/ipa_repo/source.json

## Add another source

1. Open **Sources**.
2. Tap **+**.
3. Paste the full source address. `https` links are supported.
4. Tap **Add**.
5. Open the source to browse its apps.

Long-press a source to copy its address.

Add only sources you trust. ASign does not review every third-party catalog.

## Source format

ASign can read common repository JSON used by on-device signers. A source file usually includes:

- `name`
- `identifier`
- `sourceURL`
- `apps`, each with a name, version, and download address

Use a public `https` address. Keep the JSON valid UTF-8.
