# Backbone for TV test builds

Use Backbone for TV to stream games from your PC to your TV. You’ll need [Backbone for Desktop](https://github.com/Backbone-Labs/fuji-releases/releases/latest) running on your Windows PC.

## Available previews

| Platform | Release | Download |
| --- | --- | --- |
| LG webOS TV | [0.3.22 preview](https://github.com/Backbone-Labs/backbone-for-tv-releases/releases/tag/lg-webos-v0.3.22-preview) | [LG webOS ZIP](https://github.com/Backbone-Labs/backbone-for-tv-releases/releases/download/lg-webos-v0.3.22-preview/Backbone-for-TV-LG-webOS-0.3.22-preview.zip) |

Browse [all releases](https://github.com/Backbone-Labs/backbone-for-tv-releases/releases) for release notes, checksums and earlier builds. Choose the ZIP named for your TV. GitHub’s automatic source archives contain only repository documentation.

## Install on an LG TV

These are experimental builds for [LG Developer Mode](https://webostv.developer.lge.com/develop/getting-started/developer-mode-app). An installation can replace a prior test build and interrupt a running stream. When Developer Mode is disabled, LG removes apps installed through it. You may need to pair again.

1. Download the LG ZIP. Verify its SHA-256 against the release notes and extract it.
2. Follow LG’s instructions to enable Developer Mode and register your TV with the [webOS CLI](https://webostv.developer.lge.com/develop/tools/cli-dev-guide).
3. Follow the installation commands in the included README. Use your registered TV name.
4. Open Backbone for TV and pair your own PC. Connect a controller in the TV’s Bluetooth settings or use the Backbone mobile app.

## Feedback and privacy

Anyone who can use your paired TV could control your PC during a stream. On a shared TV, sign out and remove the pairing from your PC when you finish.

To share feedback, use **Report a problem** in the app. Reports can include TV and PC logs, game and session details, controller information and your account ID if signed in. Contact [Backbone Support](https://help.backbone.com/) with the report code, TV model, firmware version and steps to reproduce. Keep pairing codes, device keys, credentials and logs private.
