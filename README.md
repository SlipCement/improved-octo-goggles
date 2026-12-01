# Webhook Repeater

A small installable PWA for sending a limited number of messages through a Discord webhook.

## Deploy
1. In the repository, open **Settings → Pages**.
2. Set the build and deployment source to **GitHub Actions**.
3. The workflow in `.github/workflows/pages.yml` will deploy the site after pushes to `main`.

## Install on Android
Open the deployed Pages URL in Chrome, tap the three-dot menu, then **Add to Home screen** or **Install app**.

## Safety limits
- Maximum 10 messages per run.
- Minimum 60 seconds between messages.
- Stops if Discord returns an error or a rate-limit response.
- Webhook URL is stored only in this browser's local storage. Keep it private.

The app sends messages only after the user presses Start and confirms.
