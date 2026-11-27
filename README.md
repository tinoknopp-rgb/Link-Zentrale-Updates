# 🔗 Link-Zentrale – Anleitung

Die Link-Zentrale zeigt dir alle Apps und Programme eines GitHub-Kontos auf einen Blick: Download-Links zum Weitergeben, QR-Codes, Bewertungen, Build-Status – und mit eigenem Token auch Werkzeuge für deine Repos.

## ⬇ Herunterladen (immer die neueste Version)
- 📱 **Android:** [Link-Zentrale.apk](https://github.com/tinoknopp-rgb/Link-Zentrale-Updates/releases/latest/download/Link-Zentrale.apk)
- 💻 **Windows:** [Link-Zentrale.exe](https://github.com/tinoknopp-rgb/Link-Zentrale-Updates/releases/latest/download/Link-Zentrale.exe)

- 🔄 **Obtainium** (automatische Updates über App-Store-Ersatz): [Zu Obtainium hinzufügen](https://apps.obtainium.imranr.dev/redirect?r=obtainium://add/https://github.com/tinoknopp-rgb/Link-Zentrale-Updates)

**Installieren**
- **Android:** Datei öffnen → „Unbekannte Apps installieren“ erlauben → Installieren.
- **Windows:** Doppelklick → bei der blauen Warnung „Weitere Informationen“ → „Trotzdem ausführen“. Keine Installation nötig.

Updates kommen automatisch: Die App meldet neue Versionen selbst („⬆ Jetzt aktualisieren“).

---

## 🚀 Erste Schritte
1. **Konto eingeben:** Beim ersten Start fragt die App nach einem GitHub-Konto (z. B. deinem eigenen Namen auf GitHub). Später änderbar unter **🛠 Werkzeuge → 👤 Konto**.
2. **Fertig:** Alle öffentlichen Repos dieses Kontos mit einer Version (Release) erscheinen als **📦 Projekt-Kasten**.

Ohne Token kannst du ansehen, kopieren, teilen und Bewertungen lesen. Für alles andere brauchst du einen eigenen Token (siehe unten).

## 📦 Projekt-Kasten
- **📤 An Tester senden / 📋 Nachricht kopieren** – fertige Nachricht mit Download-Link und Installationsanleitung
- **🔳 QR-Code** – zum Abscannen mit der Handy-Kamera
- **💬 Bewertungen** – Zahl = neue Einträge; lesen, antworten, als erledigt markieren
- Statuszeile: ✅/❌ Build · ⬇ Downloads · ★ Durchschnitt · 🐞 offene Fehler

## 🔑 Eigener Token (für Werkzeuge und Antworten)
1. **🛠 Werkzeuge → 1 Token → „Neuen Token erstellen“** – GitHub öffnet sich mit fertig ausgefüllter Maske.
2. Ablauf wählen → **Generate token** → Token kopieren → in der App einfügen → **Speichern**.

Der Token bleibt **nur auf deinem Gerät** und wird verschlüsselt gespeichert (Android-Schlüsselspeicher bzw. Windows-Schutz). In der App ist kein Schlüssel und kein Konto fest eingebaut.

## 🛠 Werkzeuge (mit Token)
| Maske | Funktion |
|---|---|
| 👤 Konto | Angezeigtes GitHub-Konto wechseln, Hinweis „Gesendet mit Link-Zentrale“ an/aus |
| 2 Repo & Links | Alle Links eines Repos kopieren/öffnen |
| 3 Neues Repo | Repo anlegen (privat/öffentlich) |
| 4 Secret | Secrets für GitHub Actions eintragen |
| 5 Ordner | Ordner anlegen/löschen |
| 6 Dateien hochladen | Dateien ins Repo laden |
| 7 Builds | Build starten, wiederholen, abbrechen |
| 8 Versionen | Releases ansehen, als neueste markieren, löschen |
| 9 Repo-Einstellungen | öffentlich/privat, Beschreibung, Themen, Webseite |
| 10 Repo löschen | braucht einen Token mit Recht `delete_repo` |

## ⚙️ Weitere Funktionen
- **⭐ Feedback** (oben): Bewertung, Vorschlag oder Fehler melden – mit Token direkt, sonst öffnet sich GitHub mit vorausgefülltem Text.
- **🇩🇪/🇬🇧** Sprache Deutsch/Englisch
- **Widget** (Android): lange auf den Startbildschirm drücken → Widgets → Link-Zentrale
- **Benachrichtigungen** (Android) bei neuen Bewertungen, fehlgeschlagenen Builds und neuen Versionen
- **Absturzschutz:** Fehlerberichte werden gemeldet; bei Problemen bietet die App eine reparierte oder die vorige Version an.

## 🧩 Eigene Projekte sichtbar machen
Ein Projekt erscheint, wenn es ein **öffentliches** Repo mit einem **Release** und einer Datei (`.apk`, `.exe`, `.zip`, `.pdf`) hat. Optional im Repo eine Datei `link-zentrale.json`:
```json
{ "beschreibung": "Kurzbeschreibung", "tester_text": "Bitte besonders X testen.",
  "links": [ { "name": "📘 Handbuch", "url": "https://…", "info": "Kurzanleitung" } ] }
```
Bewertungen sind die **Issues** des Repos (Titel z. B. `[⭐ Bewertung ★★★★☆] …`, `[💡 Vorschlag] …`, `[🐞 Fehler] …`).

## ❓ Hilfe
Fragen oder Fehler? In der App **⭐ Feedback** nutzen oder hier ein [Issue anlegen](../../issues/new).

---

### 🇬🇧 Short guide (English)
Download the APK/EXE above → enter a GitHub account on first start → all public repos with a release appear as project boxes (share links, QR code, reviews, build status). For tools (repos, secrets, builds, releases) create a token in **🛠 Tools → Token**; it stays encrypted on your device only. Switch language with 🇩🇪/🇬🇧.
