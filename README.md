# BeTTV Tischtennis-Planer & Analyse

Inoffizielle, kostenlose Android-App (Python / Flet) für den Spielbetrieb im Berliner Tisch-Tennis Verband (BeTTV / TischtennisLive). Entwickelt für Spielerinnen, Spieler und Mannschaftsführer zur schnellen Spiel-, Aufstellungs- und Saisonplanung – komplett ohne eigenen Server oder Tracking.

## Funktionen

### Persönlicher Hub & Spielkalender
- **Automatische Einrichtung:** Sucht deinen Spielernamen und aktiviert automatisch alle Mannschaften, in denen du Teil der Standardaufstellung bist (bis zu 4 aktive Teams).
- **Alles auf einen Blick:** Aktuelle LivePZ, Tabellenplätze, nächstes anstehendes Spiel sowie Favoriten-Listen für gefolgte Teams und Spieler.
- **Kombinierter Spielkalender:** Monatskalender und Spielliste für einzelne oder alle aktiven Teams mit direkter Sieg-/Gleichstand/Niederlage-Markierung.
- **Offline-Zwischenspeicher:** Speichert die zuletzt geladenen Hub-Daten und Hallenadressen lokal für Sporthallen ohne Empfang.

### Spiel-Rechner & Aufstellungsvergleich
- **Exakte Bundessystem-Quoten:** Berechnet Sieg-, Gleichstands- und Niederlage-Wahrscheinlichkeiten sowie alle 10 Einzel- und Doppel-Quoten.
- **Flexible Aufstellungsplanung:** Drag-and-Drop-Aufstellungen, Import von Ersatzspielern aus tieferen Mannschaften und freie Doppel-Auswahl (mit automatischer Erkennung häufiger Paarungen).
- **Einzel-LPZ-Chancen:** Zeigt mögliche LPZ-Änderungen pro Einzel sowie für 2:0, 1:1 und 0:2 – inklusive automatischer Erkennung erhöhter K-Faktoren (z. B. Jugend/Neulinge/Pause) und Head-to-Head-Hinweis.
- **Aufstellungsvergleich:** Vergleicht zwei Aufstellungen direkt nebeneinander inkl. Auswirkung auf das Spiel und den restlichen Saisonverlauf.
- **Spielwichtigkeit:** Zeigt anhand von 10.000 Simulationen, wie stark Sieg oder Niederlage die Chancen auf Top 2, Abstieg und Endplatzierung beeinflussen.

### Team-Übersicht & Saison-Analyse
- **10.000 Monte-Carlo-Simulationen:** Platzierungswahrscheinlichkeiten als Hybrid-Prognose (Ist-Stand + Restspielplan) oder rein nach LPZ.
- **Saison-Aufstellungsvergleich:** Vergleicht zwei Standardaufstellungen für den gesamten Rest der Saison.
- **Team-Statistik & LPZ-Check:** Zeigt Über-/Unterperformance gegenüber der LPZ-Stärke, Heim-/Auswärtsstärke, OPK/UPK/Doppel-Bilanzen, Serien, Top-Einzel und Top-Doppel.

### Spielbericht-Analyse (vergangene Spiele)
- Vergleicht Vorab-Erwartung mit dem tatsächlichen Ergebnis, ermittelt Spieler des Spiels (MVP) und größte Überraschung und bewertet die rückwirkende Saison-Auswirkung.

### Spielverlegungs-Assistent
- Prüft echte Vereins-Hallenpläne (inkl. Werktags-Kapazitäten), Spielpläne beider Teams, Hin-/Rückrundengrenzen, Sperre der letzten Spielwoche, 3-Tage-Staffelleiter-Frist und Stammspieler-Konflikte höherer Mannschaften.
- Unterstützt Heimrechtstausch, Wochentags-Filter, manuelle Hallensperren sowie 1-Tap-WhatsApp/SMS-Vorlagen für einen oder mehrere ausgewählte Ausweichtermine.

### Spielerprofile & Suche
- Findet aktive und inaktive BeTTV-Spieler.
- Interaktives, zoombares LivePZ-Verlaufsdiagramm, Form (Sieg% letzte 10 Spiele), Serien, aktueller Liga-Vergleich, Stärken/Schwächen nach LPZ-Differenz, direktes Head-to-Head gegen dich und Schnellzugriff auf aktive Teams.

### Spieltags-Tools
- **1-Tap Google Maps Navigation** und separates Kopieren der Hallenadresse.
- **WhatsApp-Spielinfo** als fertig formatierte Nachricht für die Mannschaftsgruppe.
- **Screenshot-Modus:** Button-freie Ansichten für Rechner, Aufstellungsvergleich, Team-Übersicht, Spielbericht und Profil zum schnellen Teilen.
- **Integrierte Update-Prüfung:** Benachrichtigt automatisch über neue Versionen in den GitHub Releases.

## Installation (Android)
1. Lade unter **Releases** die aktuelle `.apk`-Datei herunter.
2. Öffne die Datei auf deinem Android-Gerät und erlaube ggf. die Installation aus dieser Quelle.

## Datenschutz & Hinweis
Die App ruft öffentlich zugängliche Spielbetriebsdaten direkt von `bettv.tischtennislive.de` ab und speichert Einstellungen ausschließlich lokal auf dem Gerät. Es existiert kein eigener Server und kein Tracking. Alle Berechnungen und Verlegungshinweise sind unverbindliche Hilfsmittel – verbindlich ist allein die BeTTV-Wettspielordnung.
