# Get your device UDID

Your **UDID** is a unique device identifier. Certificate providers often need it before they can issue a mobile provisioning profile.

## In ASign (after install)

1. Open **Settings**.
2. Tap **Get Device UDID** and follow the guided flow (remote profile on `res.asignapp.com`).
3. When the UDID appears in Settings, use the **copy** button to copy it.

## During website install

When the official install page is live:

1. Open `https://YOUR_SITE/#install` in Safari.
2. Tap **Get UDID** and allow the configuration profile download.
3. Install the profile in **Settings → Profile Downloaded**.
4. Safari returns you to the site with your UDID filled in.

Profile URL used by the app flow:  
https://res.asignapp.com/mobileconfig/asign.mobileconfig

## Online tool (website)

If your site deploys the tools page:

- Open `https://YOUR_SITE/tools` and use the **UDID** section.

## Privacy

The UDID identifies your device. Share it only with services you trust for provisioning. ASign stores it locally on your device for your convenience (for example copy in Settings).