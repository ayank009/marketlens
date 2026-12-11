# Market Lens — Privacy Policy

Last updated: 11 December 2026

Market Lens is a desktop charting and analysis terminal for Windows. This policy
describes exactly what the app stores and where it goes.

## What stays on your PC

- Watchlists, chart drawings, alerts, layouts, journal entries and settings are
  written to your own Windows user profile, under
  `%LOCALAPPDATA%\SectorwiseTradingViewNavigator`.
- There is no telemetry, no analytics SDK, no advertising identifier and no
  background upload of usage data.
- No account, e-mail address or password is ever sent to Market Lens servers,
  because Market Lens has no servers.

## Google sign-in (optional)

Signing in with Google is optional. When you use it:

- Google returns your name, e-mail address and profile picture so the app can
  label your workspace.
- The app requests **one** Google permission: `drive.appdata` — the hidden,
  app-only folder inside your own Google Drive. The app cannot see, read or
  modify any other file in your Drive.
- Your synced data (the six JSON files listed below) is written to that private
  folder in **your** Drive account. Market Lens has no copy.
- A refresh token is stored only on your PC, encrypted with Windows DPAPI for
  your Windows user. It is never exported, logged or transmitted anywhere except
  to Google's token endpoint.
- Signing out revokes the Google grant and deletes the stored token.

Files written to your Google Drive app folder:

`ml-watchlists.json`, `ml-drawings.json`, `ml-alerts.json`, `ml-layout.json`,
`ml-journal.json`, `ml-settings.json`, `ml-snapshot.json`

## Third parties

- **Google** (only if you sign in) — identity and Drive app-folder storage,
  governed by Google's own privacy policy.
- **GitHub** — hosts the public release downloads and the update manifest.
  Downloading an update is a normal HTTPS request; no personal data is sent.

Market Lens does not sell, rent or share personal data with anyone.

## Deleting your data

- Local data: uninstall the app, or delete
  `%LOCALAPPDATA%\SectorwiseTradingViewNavigator`.
- Cloud data: inside the app, open the account panel and use **Delete account
  data** with the cloud option enabled. That removes the `ml-*.json` files from
  your Google Drive app folder and the local vault for that account.

## Market data

Quotes and candles are fetched from public market data endpoints. Those requests
carry only the symbol and interval being charted.

## Contact

Open an issue at <https://github.com/ayank009/marketlens/issues>.
