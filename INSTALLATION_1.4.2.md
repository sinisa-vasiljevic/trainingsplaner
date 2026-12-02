# Trainingsplaner 1.4.2

## Installation
Alle sechs Dateien app.js, config.js, index.html, styles.css, sw.js und version.json aus diesem ZIP im GitHub-Repository im Hauptverzeichnis ersetzen. INSTALLATION_1.4.2.md ist nur eine Anleitung. Icons, Manifest, Firebase-Regeln und Cloud Functions unveraendert lassen.

## Aenderungen
- Manuelle Aktivierung: Firestore-Echtzeitlistener, kein 15-Sekunden-Intervall mehr.
- Automatische Planwechsel: Timer zum vorgesehenen Zeitpunkt, erneute Pruefung bei Rueckkehr in den Vordergrund.
- Versionspruefung: nur beim App-Start und bei Rueckkehr aus dem Hintergrund (auch Fokus/Pageshow); bei neuer Version automatisches Neuladen.
- Sichtbare Versionsnummer, Cache-Namen und Asset-URLs einheitlich 1.4.2.
- Doppelte Firestore-Abonnements entfernt.

## Hinweis
Ein bereits laufender alter Build kann neue Update-Logik nicht rueckwirkend ausfuehren. Fuer den Uebergang auf 1.4.2 kann einmaliges Schliessen und erneutes Oeffnen erforderlich sein. iOS kann Hintergrundausfuehrung anhalten. Ein Live-Test mit Firebase und zwei Endgeraeten steht aus.
