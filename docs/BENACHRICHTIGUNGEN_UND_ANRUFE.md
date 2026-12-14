# PEERfect – Benachrichtigungen und Anrufe

**Stand:** 14.12.2026  
**Status:** Produktkonzept und empfohlene Standardregeln; technische Machbarkeit im dezentralen Betrieb noch zu prüfen

## 1. Leitprinzip

Benachrichtigungen und Anrufe sollen einfach, zuverlässig und datenschutzfreundlich sein. Sie müssen zur verbindlichen PEERfect-Architektur passen: direkte App-zu-App-Kommunikation, Ende-zu-Ende-Schutz, kein zentraler PEERfect-Server, kein Push-/Relay-Fallback und keine Cloud-Zwischenspeicherung.

Daraus folgt eine wichtige technische Grenze: Eine App kann ein vollständig beendetes oder ausgeschaltetes Gerät ohne einen erreichbaren direkten Kommunikationsweg nicht zuverlässig aus der Ferne wecken. PEERfect darf deshalb keine jederzeitige Zustellung oder Erreichbarkeit versprechen. Android-Systembenachrichtigungen können lokale Ereignisse anzeigen; neue entfernte Nachrichten/Anrufe können nur signalisiert werden, wenn das Gerät bzw. die App direkt erreichbar ist und Android den Hintergrundbetrieb zulässt.

## 2. Benachrichtigungsarten

Vorgesehen sind getrennte, verständliche Kategorien:
- Neue Einzelchat-Nachricht
- Neue Gruppenchat-Nachricht
- Direkte Erwähnung bzw. gezielte Ansprache in einer Gruppe
- Eingehender Sprachanruf
- Später optional: eingehender Videoanruf
- Verpasster Anruf
- System-/Sicherheitsmeldungen, z. B. neue Geräteverknüpfung oder geänderte Freigabe

Benachrichtigungen sollen nicht unnötig doppelt erscheinen. Ist ein Chat gerade sichtbar und aktiv geöffnet, kann die normale Nachrichtenbenachrichtigung unterdrückt werden; Anrufe und wichtige Sicherheitsereignisse bleiben davon ausgenommen.

## 3. Persönliche Benachrichtigungseinstellungen

Ein zentraler Bereich **„Benachrichtigungen“** bietet einfache globale Einstellungen:
- Benachrichtigungen insgesamt ein/aus (soweit Android-Berechtigungen dies erlauben).
- Ton ein/aus.
- Vibration ein/aus.
- Vorschau des Nachrichtentextes: vollständig, nur Absender/Chatname oder keine Vorschau.
- Optionaler ruhiger Zeitraum / Nicht-stören-Zeitplan.
- Testfunktion für den ausgewählten Benachrichtigungston.

Zusätzlich können Nutzer je bestätigtem Kontakt und je Gruppe individuell einstellen:
- Normal benachrichtigen.
- Nur stumm (Nachrichten bleiben sichtbar und werden nicht blockiert).
- Optional nur Erwähnungen benachrichtigen (für Gruppen).

Stummschalten ist ausdrücklich keine Blockierung und entfernt keinen Kontakt. Blockieren bleibt eine separate Sicherheits-/Kontaktfunktion.

## 4. Töne und Vibration

- Verständliche Standardtöne für Nachricht, Anruf und verpassten Anruf.
- Nutzer können aus den von PEERfect bereitgestellten Tönen wählen; eigene Töne können später optional unterstützt werden.
- Nachrichten- und Anrufton werden getrennt eingestellt.
- Vibration ist separat schaltbar.
- Android-Kanäle und die Systemregeln für Benachrichtigungen werden respektiert. PEERfect darf Nutzerentscheidungen in Androids Systemeinstellungen nicht heimlich umgehen.
- Anrufe erhalten eine eigene, deutlich erkennbare Benachrichtigungskategorie, damit sie nicht versehentlich wie gewöhnliche Chatnachrichten stummgeschaltet werden.

## 5. Nicht-stören und Status

Die Funktionen bleiben klar getrennt:
- **Beschäftigt** ist ein sichtbarer Anwesenheitsstatus und bedeutet nicht automatisch, dass Nachrichten oder Anrufe technisch blockiert werden.
- **Nicht stören** steuert die lokale Benachrichtigung: keine normalen Töne/Vibrationen im gewählten Zeitraum. Der Nutzer kann Ausnahmen erlauben, z. B. bestimmte Kontakte oder Anrufe.
- **Als Offline anzeigen** verbirgt Online- und Zuletzt-online-Informationen. Es ist keine Blockierung und keine Garantie, dass das Gerät unerreichbar ist.
- **Offline** beschreibt den angezeigten bzw. bekannten Verbindungszustand, nicht zwingend eine vom Nutzer aktivierte Ruhefunktion.

Empfohlener Standard: Eingehende Anrufe dürfen bei „Beschäftigt“ weiterhin ankommen; die Oberfläche zeigt dem Anrufer keine Verfügbarkeitsgarantie. Nutzer können Anrufe separat über Nicht-stören-Regeln oder Kontaktstummschaltung leiser behandeln.

## 6. Anrufe – erster Funktionsumfang

Empfehlung: zuerst **1:1-Sprachanrufe** planen und technisch prüfen. Videoanrufe sowie Gruppenanrufe bleiben spätere Ausbaustufen, damit die erste Version überschaubar und robust bleibt.

Ablauf:
1. Kontakt startet einen Sprachanruf aus dem Einzelchat oder Kontaktprofil.
2. Empfänger sieht eine klare Anrufanzeige mit Annehmen und Ablehnen.
3. Bei Annahme wird eine direkte, verschlüsselte Geräteverbindung aufgebaut.
4. Bei Ablehnung erhält der Anrufer eine neutrale Rückmeldung.
5. Bei Nichterreichbarkeit oder Zeitüberschreitung wird der Anruf als nicht zustande gekommen/verpasst angezeigt, sofern der Anrufer den Versuch lokal nachvollziehen kann.
6. Während des Gesprächs gibt es gut erreichbare Funktionen: Mikrofon stummschalten, Lautsprecher, Gespräch beenden. Audioausgabe über Bluetooth/Headset folgt den Android-Audio-Routen.
7. Nach Gesprächsende erscheint ein Eintrag im Chat/Anrufverlauf mit Zeit und Dauer. Keine Gesprächsinhalte werden protokolliert.

Ein Videoanruf wird erst nach gesonderter technischer Prüfung ergänzt. Gruppenanrufe sind nicht Teil der ersten Ausbaustufe.

## 7. Verpasste Anrufe und Rückruf

- Ein verpasster Anruf wird im betreffenden Einzelchat und in einer Anrufliste angezeigt.
- Rückruf ist mit einem Fingertipp möglich.
- Ein verpasster Anruf löst keine automatische Rückrufschleife aus.
- Bei blockiertem Kontakt werden keine Anrufe angenommen oder signalisiert.
- Bei stummgeschaltetem Kontakt bleibt der Anruf sichtbar, aber ohne normalen Ton/Vibration, sofern der Nutzer keine Ausnahme festgelegt hat.

## 8. Verbindung, Sicherheit und Privatsphäre

- Anrufmedien und Signalisierung müssen kryptografisch an die bestätigte Geräte-/Kontaktidentität gebunden sein.
- Kein zentraler Vermittlungsserver, kein TURN, kein Medienrelay und keine Cloudaufzeichnung.
- Wenn kein direkter Pfad möglich ist, wird der Anruf nicht über einen fremden Dienst umgeleitet. PEERfect zeigt eine verständliche Meldung und erlaubt einen erneuten Versuch.
- Keine automatische Aufzeichnung von Gesprächen.
- Mikrofon/Kamera werden nur nach erkennbarer Nutzeraktion und erforderlicher Android-Berechtigung verwendet.
- System-Benachrichtigungen sollen auf dem Sperrbildschirm standardmäßig keine sensiblen Nachrichtentexte offenlegen; Nutzer können die Vorschau bewusst freigeben.
- Kontaktstummschaltung, Blockierung und Nicht-stören sind drei verschiedene Funktionen und dürfen in UI oder Technik nicht vermischt werden.

## 9. Zusammenspiel mit Ivy und automatischen Antworten

- Ivy-Autoantworten bleiben eine separate, vom Nutzer kontrollierte Funktion.
- Eine automatische Textantwort darf nicht automatisch einen Anruf annehmen oder ablehnen.
- Bei einem eingehenden Anruf wird keine Chat-Autoantwort gesendet, sofern der Nutzer nicht später ausdrücklich eine separate Anruf-Abwesenheitsfunktion aktiviert.
- Eine solche spätere Anruf-Abwesenheitsnachricht muss klar als Nachricht nach verpasstem/abgelehntem Anruf erkennbar sein und darf keine Erreichbarkeit vortäuschen.
- Antwortschleifen und wiederholte Benachrichtigungen sind zu verhindern.

## 10. Empfohlene einfache Bedienoberfläche

**Einstellungen → Benachrichtigungen**
- Nachrichten: Ton / Vibration / Vorschau
- Anrufe: Klingelton / Vibration
- Gruppen: alle Nachrichten / nur Erwähnungen / stumm
- Nicht stören: Zeitplan und erlaubte Ausnahmen
- Pro Kontakt oder Gruppe: normal / stumm / nur Erwähnungen (Gruppen)

**Kontakt → Anrufen**
- Sprachanruf starten
- Kontakt stummschalten
- Kontakt blockieren (separate Sicherheitsaktion)

**Während eines Anrufs**
- Mikrofon
- Lautsprecher / Bluetooth-Audio
- Beenden

## 11. Technische Prüfaufgaben vor Umsetzung

1. Prüfen, welche direkte Android-zu-Android-Verbindungsstrategie Anrufe und Nachrichten ohne zentralen Signalisierungs- oder Push-Dienst realistisch ermöglicht.
2. Grenzen für eingehende Anrufe bei App im Hintergrund, Doze, Energiesparmodus, App-Zwangsbeendigung und ausgeschaltetem Gerät messen.
3. Android-Benachrichtigungskanäle, Laufzeitberechtigung und Full-Screen-Intent-Regeln für Anrufanzeigen passend zur Zielversion prüfen.
4. Audio-Routing (Bluetooth, kabelgebundene Headsets, Lautsprecher), Audiofokus und Unterbrechungen durch Mobilfunkanrufe testen.
5. Kryptografische Identitätsbindung, Replay-Schutz und sichere Sitzungsbeendigung spezifizieren.
6. Datenschutz der Sperrbildschirm-Vorschau und lokale Anrufhistorie festlegen.
7. UI-/Accessibility-Verhalten für große Schrift, klare Aktionen und barrierearme Anrufsteuerung planen.

**Status:** Produktumfang und empfohlene erste Ausbaustufe festgelegt. Direkte Erreichbarkeit, Android-Hintergrundverhalten und Anrufprotokoll sind vor Implementierung technisch zu validieren. Keine App-Implementierung, Builds oder GitHub Actions gestartet.
