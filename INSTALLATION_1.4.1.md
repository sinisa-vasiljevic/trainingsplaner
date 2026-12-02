# Trainingsplaner 1.4.1

Alle sieben Dateien aus diesem ZIP im GitHub-Repository im Hauptverzeichnis ersetzen. Icons, Manifest, Firebase-Regeln und Cloud Functions unveraendert lassen.

Aenderungen: Planwechsel-Timer fuer den naechsten geplanten Termin; zusaetzliche 5-Sekunden-Pruefung und Pruefung bei Sichtbarkeit, Fokus und Online-Rueckkehr; doppelte Firestore-Abonnements und Berechnungen entfernt; einheitliche Versionierung. Die manuelle Aktivierung bleibt unveraendert.

Nach dem Deployment die App auf jedem Geraet einmal neu starten, um Version 1.4.1 zu laden. Danach sollen weitere Wechsel ohne Neustart erscheinen.

Testgrenze: Kein echter Firebase-End-to-End-Test mit zwei Endgeraeten. iOS kann Hintergrund-Timer pausieren; bei Rueckkehr wird der Plan erneut ermittelt.
