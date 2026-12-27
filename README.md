# Win11 Gaming Tuner

Ein deutsches Windows-11-Tool für Gaming-Tuning, Datenschutz,
Treiber-Check und Online-Gaming – eine einzige EXE, keine
Installation, kein .NET nötig.

> **Hinweis:** In diesem Repository liegen nur die Downloads
> (Releases). Der Quellcode wird hier nicht veröffentlicht.

## Download

Die aktuelle Version gibt es unter
[Releases](../../releases/latest):

- `Win11-Gaming-Tuner.exe` herunterladen und doppelklicken.
- `SHA256SUMS.txt` enthält die Prüfsumme der EXE.

Danach nie wieder von Hand herunterladen: Ab Version 2.2.0
prüft der Tuner beim Start selbst, ob es ein neues Release
gibt, und aktualisiert sich nach einem Klick auf
„Jetzt aktualisieren“ automatisch.

## Was der Tuner kann

- **Online-Gaming 1-Klick:** Nach einer Windows-Neuinstallation
  mit einem Klick alles für beste Latenz und wenig
  Eingabeverzögerung einrichten – inklusive Messung
  vorher/nachher, Sicherung und „Alles zurücksetzen“.
- **277 Einträge, alles Deutsch:** 110 Einstellungen
  (Gaming & Leistung, Datenschutz, Anpassung, Netzwerk &
  Sicherheit, System & Energie), 53 Bloatware-Apps,
  51 Dienste, 21 Bereinigungen, 42 Winget-Apps.
  Jeder Eintrag mit Erklärung, Risikostufe und
  Rückgängig-Funktion; was schon richtig eingestellt ist,
  steht grün da und ist abgewählt. Keine doppelten Einträge.
- **Treiber-Check:** NVIDIA direkt gegen den Hersteller-Katalog
  prüfen und updaten, AMD über das offizielle Auto-Detect-Tool,
  Intel über den Driver & Support Assistant, übrige Geräte
  über Windows Update. Mainboard/BIOS werden erkannt –
  BIOS wird niemals automatisch geflasht.
- **Suche, Presets, Profil** exportieren/importieren,
  Live-Protokoll, Wiederherstellungspunkt.
- **Auto-Update:** Prüfung beim Start, Banner bei neuer
  Version, Download nur nach Klick und nur von GitHub,
  Prüfsummen-Kontrolle vor dem Ersetzen, alte Version als
  Rückfall. Kein Zwangs-Update.

## Voraussetzungen

- Windows 11 (64 Bit), Windows 10 geht größtenteils auch
- Admin-Rechte (Windows fragt beim Start – die braucht das
  Tool für Dienste, Registry, TRIM, DISM/SFC, Treiber und
  Updates)
- Internet für Treiber-Check, Winget und Auto-Update

## SmartScreen-Hinweis

Beim ersten Start kann Windows warnen: „Windows hat Ihren
PC geschützt“. Das liegt nur daran, dass die EXE nicht
kostenpflichtig signiert ist. Über „Weitere Informationen“
→ „Trotzdem ausführen“ startet der Tuner. Wer will, kann
vorher die SHA256-Prüfsumme aus dem Release mit der
heruntergeladenen Datei vergleichen.

## Sicherheit

- Alle Einstellungen sind umkehrbar.
- Riskante Einträge sind rot markiert, nie vorausgewählt
  und nie in einem Preset.
- Downloads nur von Hersteller-Domains bzw. GitHub,
  Treiber-Installer nur nach Signaturprüfung.
- Keine Eingriffe in Spiele (keine DLLs, keine Mods) –
  nur Windows-Einstellungen außerhalb der Spiele.
