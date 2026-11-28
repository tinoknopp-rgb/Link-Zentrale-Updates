# Datenschutzerklärung – Link-Zentrale

*Stand: November 2026 · English version below*

**Kurz:** Die Link-Zentrale sammelt keine Daten. Es gibt keinen eigenen Server, keine Werbung, keine Analyse- oder Tracking-Dienste.

## Was die App tut
- Sie ruft öffentliche Informationen von **GitHub** ab (Repos, Releases, Issues, Build-Status) – direkt zwischen deinem Gerät und GitHub. Dabei gelten die Datenschutzbestimmungen von GitHub: https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement
- Sie prüft bei GitHub, ob es eine neue Version der App gibt.

## Was auf deinem Gerät gespeichert wird
- Das gewählte **GitHub-Konto** (Name) und deine Einstellungen.
- Dein **GitHub-Token**, falls du einen einträgst – **verschlüsselt** (Android-Schlüsselspeicher bzw. Windows-Datenschutz) und nur auf deinem Gerät. Er wird ausschließlich an GitHub gesendet.
- Zwischengespeicherte Links und gelesene Bewertungen, damit die App auch offline etwas anzeigt.

## Was gesendet wird – nur auf deinen Wunsch
- **Antworten, Bewertungen und Feedback** schickst du selbst ab; sie erscheinen als öffentliche Einträge (Issues) auf GitHub unter deinem Konto.
- **Fehlerberichte** nach einem Absturz werden nur gesendet, wenn du einen eigenen Token eingetragen hast – als öffentlicher Eintrag unter deinem GitHub-Konto. Sie enthalten die Fehlermeldung, die App-Version und die Android- bzw. Windows-Version, keine persönlichen Daten.

## Berechtigungen (Android)
- **Internet:** für GitHub.
- **Benachrichtigungen:** für neue Bewertungen und Updates.
- **Apps installieren:** nur für das Selbst-Update.

## Löschen
App deinstallieren bzw. Ordner `%APPDATA%\Link-Zentrale` löschen – dann sind alle lokalen Daten weg. Token kannst du jederzeit auf https://github.com/settings/tokens widerrufen.

## Kontakt
Über die Issues dieses Repos: https://github.com/tinoknopp-rgb/Link-Zentrale-Updates/issues

---

# Privacy Policy – Link-Zentrale

**Short:** Link-Zentrale collects no data. There is no own server, no ads, no analytics or tracking.

- The app reads public information from **GitHub** directly between your device and GitHub (GitHub's privacy statement applies) and checks GitHub for app updates.
- Stored **on your device only**: the chosen GitHub account name, settings, cached links, and – if you enter one – your **GitHub token, encrypted** (Android Keystore / Windows DPAPI). The token is only sent to GitHub.
- Sent **only by your action**: replies, reviews and feedback (public GitHub issues under your account). Crash reports are only sent if you entered your own token, as a public issue under your account, containing the error, app and OS version – no personal data.
- Android permissions: Internet (GitHub), notifications (new reviews/updates), install packages (self-update only).
- Delete: uninstall the app / delete `%APPDATA%\Link-Zentrale`; revoke tokens at https://github.com/settings/tokens.
- Contact: https://github.com/tinoknopp-rgb/Link-Zentrale-Updates/issues
