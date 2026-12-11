# Market Lens

TradingView-based market workspace. Watchlists, drawings, alerts, layouts, journal and settings
sync through your own Google Drive, so the same workspace follows you to every PC.

## Download & install

1. Get the installer: **[MarketLensSetup.exe](https://github.com/ayank009/marketlens/releases/latest/download/MarketLensSetup.exe)**
2. Run it. Windows SmartScreen may warn because the setup is unsigned — click **More info → Run anyway**.
3. Launch **Market Lens** from the Start menu or Desktop shortcut.
4. Sign in with your Google account. Your data is stored in your own Drive (app-only folder). Nobody else can read it.

No extra files are needed after install. Everything lives inside `MarketLens.exe`.

## Updates

The app checks this repository on startup and every few hours.

- A notice appears when a new version is out.
- One click on **Download update** fetches it, verifies the SHA-256, swaps the binary silently in the
  background and restarts — no installer window, no prompts.
- If a new build fails to start, it rolls back to the previous working version automatically.
- Your data is untouched by updates.

## Files in this repository

| File | Purpose |
| --- | --- |
| `MarketLensSetup.exe` | Per-user installer (recommended) |
| `MarketLens.exe` | Single-file app payload, also used for self-update |
| `latest.json` | Signed update manifest read by the app |

## Privacy

See [PRIVACY.md](PRIVACY.md). In short: the app talks to Google Drive and TradingView only.
No telemetry, no third-party analytics, no server of ours in the middle.

## Support

Open an issue in this repository or write to the support address listed on the Google consent screen.
