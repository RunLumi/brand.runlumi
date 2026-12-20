# Telemetry guidance (RunLumi brand)

This repository holds shared RunLumi brand rules and documentation; it has no product runtime and sends no telemetry itself.

Canonical product telemetry checklist: <https://github.com/RunLumi/telemetry/blob/main/docs/ADOPTING.md>.

## For RunLumi apps, games, and sites

When writing brand copy, privacy summaries, store descriptions, or footer text for any RunLumi product that ships with the shared telemetry module:

- **Do not claim** "no data collected", "no analytics", or "no network requests" where default-on anonymous usage statistics are enabled.
- **Keep claims that remain true**, such as "no ads", "no account required", "works offline", and "your content stays on this device" (when applicable).
- **Standard Settings switch copy:** "Share anonymous usage statistics" — "App opens, session length and feature counts. Never the content you enter." (localized across supported languages).
- **Short disclosure:** Sends anonymous usage statistics to our own server (`https://telemetry.runlumi.app`). Not linked to you, not used for tracking, and can be turned off in Settings.
