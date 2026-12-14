# Min E Tax – Downloads, Dokumentation und Rechtstexte

Dieses öffentliche Repository bündelt Informationen und Downloads zu Min E Tax. Die App selbst benötigt keinen von uns betriebenen Server.

## GitHub Pages

Die statische Jekyll-Seite liegt im Stammverzeichnis und ist vorbereitet. Zum Veröffentlichen in GitHub **Settings → Pages → Build and deployment** auswählen:

- **Source:** Deploy from a branch
- **Branch:** `main`
- **Folder:** `/(root)`

Nach dem Speichern veröffentlicht GitHub die Seite unter [tliebold.github.io/min-e-tax-legal](https://tliebold.github.io/min-e-tax-legal/). Die Seite ist erst nach Aktivierung und erfolgreichem Deployment erreichbar. Die Rechtstexte dort sind vorerst Entwürfe und dürfen noch nicht als fertige Store-Datenschutzerklärung verwendet werden.

## Nutzerdokumentation

- [Kurzanleitung für Windows](docs/bedienungsanleitung.md)

## Downloads

Windows-Installer und Versionshinweise werden im Tab [Releases](https://github.com/tliebold/min-e-tax-legal/releases) veröffentlicht. Das Hauptprojekt und sein Quellcode liegen in [tliebold/min-e-tax](https://github.com/tliebold/min-e-tax).

Das Hauptrepo ist für Releases vorbereitet, die den Windows-Installer hierher spiegeln. Dafür muss im Hauptrepo das Secret `MIN_E_TAX_LEGAL_REPO_TOKEN` mit einem GitHub-Token hinterlegt werden, das Schreibzugriff auf dieses Repo hat. Bis dahin werden Installer-Releases nur im Hauptrepo veröffentlicht.

## Rechtstexte

Die Dateien in [legal/](legal/) sind Arbeitsentwürfe und Prüfpunkte, keine freigegebenen Rechtstexte:

- [Impressum – Entwurf](legal/impressum-entwurf.md)
- [Datenschutzerklärung – Entwurf](legal/datenschutz-entwurf.md)
- [AGB – Entwurf und Prüfpunkte](legal/agb-entwurf-pruefpunkte.md)
- [Steuerlicher Hinweis – Entwurf](legal/steuerlicher-hinweis.md)

Für die endgültige Anbieterkennzeichnung fehlen der vollständige Name, eine ladungsfähige Anschrift und die Kontakt-E-Mail des rechtlichen Anbieters. Die Anschrift ist öffentlich sichtbar; ein Postfach allein reicht dafür.

**Dieses Repository ist noch nicht bereit, als Rechtstext-URL in einem Store eingetragen zu werden.**
