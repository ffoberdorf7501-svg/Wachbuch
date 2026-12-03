# App der Freiwilligen Feuerwehr Oberdorf im Burgenland

Interne Web-App (PWA) für Termine, Aufgaben, Fahrzeuge, Geräte, Ausbildung, Bewerbe, Behelfe und Einsatz-Tools.

- **Adresse:** https://ffoberdorf7501-svg.github.io/Wachbuch/
- **Programm:** dieses Repository, veröffentlicht über GitHub Pages
- **Daten und Anmeldung:** Google Firebase (Projekt `wachbuch-1f8bf`, Firestore in Frankfurt / europe-west3)
- **Zugriffsregeln:** `firestore.rules` (in der Firebase-Konsole unter Firestore → Regeln einfügen)

Im Repository liegen **keine Mitgliederdaten**. Die Firebase-Konfiguration in `index.html` ist öffentlich und kein Geheimnis; geschützt werden die Daten durch die Firestore-Regeln.

## Dateien
- `index.html` – die App
- `manifest.webmanifest`, `sw.js`, `icons/` – Installation am Handy und Offline-Start
- `files/` – Logos, Knotenbilder und PDFs (Ausbildungsschema, Lernplattform, Einwilligungserklärung)
- `firestore.rules` – wer was lesen und schreiben darf
