# MoneyGram for Android

This unofficial build is based on the public [AyuGram Android source](https://github.com/AyuGram/AyuGram4A/tree/7013145676d36d82ee13c02a89f72097b7490dcd).

In a regular private chat, open the three-dot menu and select **Visual gift**. Choose Pocket Aurora, Moon Lantern, or Comet Postcard. The app inserts the gift into your draft. Send it as you would any other message. Recipients can read it in any Telegram client. In MoneyGram, tapping the message opens the animated card preview. These cards are decorative and have no monetary value.

The existing **Local Telegram Premium** setting is under AyuGram preferences. The build excludes Chimera binaries and disables collection of deleted and edited message history because the public source lacks the corresponding implementations. Crash reporting and analytics collection are disabled in this build. The gift feature uses the existing Telegram message transport and requires no additional account or server.

## Android build

The GitHub workflow builds a signed Android APK for arm64 devices. It requires the repository's `TELEGRAM_API_ID`, `TELEGRAM_API_HASH`, `ANDROID_KEYSTORE` and `ANDROID_KEYSTORE_PASSWORD` secrets. The Android keystore is supplied as base64 with alias `ayugifts`. Keep the signing key for future updates.

Run **Build and publish Android APK** from GitHub Actions. A successful build publishes `MoneyGram-arm64.apk` and its SHA-256 checksum. The stable download path is `/releases/latest/download/MoneyGram-arm64.apk` within the repository.

Telegram client API credentials are compiled into the APK. Treat access to the APK as access to those app credentials.
