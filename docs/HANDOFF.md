# PEERfect – Projektübergabe

**Stand:** 13.12.2026  
**Status:** Konzept- und Startphase  
**Arbeitsbranch:** `development`

## 1. Projektziel

PEERfect ist ein privater Familien-Messenger mit direkten Peer-to-Peer-Dateifreigaben. Der Schwerpunkt liegt auf einer einfachen, Explorer-ähnlichen Dateiverwaltung zwischen registrierten Familienmitgliedern.

Die App-Oberfläche und alle von uns erstellten Texte sind ausschließlich **Deutsch**. Keine Mehrsprachigkeits- oder Übersetzungsphase.

## 2. Verbindliche GitHub-Regeln

- Repository: `music4ever2026-collab/PEERfect`
- `development` ist der einzige Arbeitsbranch.
- `main` bleibt unangetastet, außer der Nutzer sagt ausdrücklich: „Please Main überschreiben“.
- Vor jeder Änderung aktuellen Branch-Head und bei bestehenden Dateien deren Blob-SHA abrufen.
- Sinnvolle, klar benannte Commits.
- Keine Builds oder GitHub Actions ohne bewusste Entscheidung starten.
- Niemals grüne Builds oder bestandene Tests behaupten, ohne sie tatsächlich geprüft zu haben.
- Handover-Dokumentation nach relevanten Arbeitsschritten aktualisieren.
- Repository bleibt während der Entwicklung öffentlich; der Nutzer möchte es nach Fertigstellung privat stellen. Öffentlicher Quellcode ist bis dahin einsehbar.

## 3. Messenger

Geplant:
- Einzelchats und Gruppenchats.
- Familienkontakte und Erkennung registrierter Familienmitglieder.
- Keine öffentliche Benutzerliste.
- Ende-zu-Ende-verschlüsselte Nachrichten.
- Sichere Geräte- und Identitätsbindung.

Die konkreten Chat-Funktionen und das Onboarding werden noch spezifiziert.

## 4. Dateifreigaben

- Jedes Familienmitglied besitzt einen eigenen Freigabebereich.
- Nutzer können eigene Ordner und Dateien frei organisieren (Explorer-Prinzip).
- In der Freigabeübersicht erscheinen Familienmitglieder und deren freigegebene Ordner/Dateien.
- Ordner öffnen, Dateien markieren, Mehrfachauswahl, Datei-/Ordnerdownload, Uploads und Dateiinformationen sind vorgesehen.
- Freigaben sind unabhängig vom Chatverlauf.
- Nicht ausdrücklich freigegebene Inhalte bleiben privat; es gibt keinen zusätzlichen Privat-Schalter.
- Freigabeoptionen:
  1. **ALLE freigeben** – alle registrierten Familienmitglieder, auch künftig hinzugefügte.
  2. **Personen auswählen** – nur ausdrücklich ausgewählte Familienmitglieder.
- Der Eigentümer kontrolliert seine Freigaben und kann sie widerrufen.
- Fremde Freigaben dürfen nicht direkt weitergeteilt werden. Wer eine fremde Datei weitergeben möchte, lädt sie herunter und stellt seine eigene Kopie selbst bereit.
- Rechte für Anzeigen, Herunterladen, Hochladen und Löschen müssen je Ordner/Datei präzise modelliert werden.

## 5. Dateiübertragung – verbindliche Architekturentscheidung

**Ausschließlich direkte Peer-to-Peer-Übertragung. Kein Datei-Cloudspeicher und kein Datei-Relay.**

- Dateien bleiben auf dem Gerät ihres Eigentümers.
- Direkte verschlüsselte Geräteverbindungen.
- Übertragung in Blöcken mit gespeichertem Fortschritt und Wiederaufnahme.
- Ist der Eigentümer offline oder nicht erreichbar, pausiert der Transfer und wartet auf erneute Erreichbarkeit.
- Ein Vermittlungs-/Signalisierungsdienst darf nur notwendige Verbindungsinformationen vermitteln, keine Dateiinhalte speichern oder weiterleiten.
- Wenn keine direkte Verbindung möglich ist, wird gewartet; kein automatischer Relay-Fallback.
- Android-Hintergrundbetrieb muss über einen geeigneten Foreground Service mit sichtbarer Benachrichtigung, Wiederaufnahme und Rücksicht auf Akkuoptimierungen geplant werden.
- Ein App-Schalter soll den Hintergrund-Datenaustausch aktivieren/deaktivieren.
- Offline-Geräte können ihre lokalen Dateien nicht bereitstellen. Es gibt keinen zentralen Ersatzspeicher.

## 6. Sicherheit und Schlüssel

- Etablierte, geprüfte Kryptografie verwenden; keine eigene Kryptografie erfinden.
- Ende-zu-Ende-Verschlüsselung für Chats und Dateien.
- Geräte-/Identitätsbindung, sichere Schlüsselverwaltung und serverseitige Autorisierung.
- Widerruf stoppt künftige Zugriffe; bereits heruntergeladene Kopien lassen sich nicht zuverlässig fernlöschen.
- Keine absolute Sicherheit versprechen.

### Bestehendes Lizenz-/Key-System prüfen

Der Nutzer möchte die Key-Funktion aus seinem bestehenden Licence-Manager-Projekt frühzeitig in PEERfect integrieren und die Updatefähigkeit von Anfang an berücksichtigen.

Gefundenes Referenzprojekt: `firetvstick2k2-afk/Licence_Studio`, Branch `development`. Dessen README beschreibt TSL1-Lizenz-Tokens mit ECDSA P-256 / SHA256withECDSA, einem privaten Signaturschlüssel im Android Keystore und einem öffentlichen Verifikationsschlüssel. Das ist zunächst nur ein geprüfter Hinweis auf die vorhandene Architektur – **nicht ungeprüft als PEERfect-Spezifikation übernehmen**. Insbesondere muss geklärt werden, welche konkrete Key-Funktion der Nutzer meint und wie sie in PEERfects Vertrauensmodell passt.

Die vier vom Nutzer erwähnten GitHub Secrets für Key-/Update-Infrastruktur sind noch nicht verifiziert. Namen und Zweck aus den vorhandenen Projekt-Workflows ermitteln, nicht raten. Geheimnisse niemals in den Quellcode schreiben.

## 7. Updates

Updatefähigkeit von Beginn an mitplanen. Vor Implementierung klären:
- Versions-/Release-Metadaten und Update-Prüfung.
- Signaturprüfung und Vertrauenskette.
- Sichere Verteilung und Installation unter Android (Android-Systembestätigung bzw. geeigneter offizieller Installationsweg).
- Die vier vorhandenen GitHub Secrets und ihre exakten Aufgaben.
- Keine privaten Signaturschlüssel in Git oder APK einbetten.

## 8. Aktueller GitHub-Stand

- Repository wurde als öffentlich bestätigt.
- Default-Branch: `main`.
- Initialer Commit: `129277b77aefc2e934ac7260249c3566d4ff1bd2`.
- `README.md` enthält bisher nur `# PEERfect`.
- Branch `development` wurde am 13.12.2026 auf dem initialen Commit angelegt.
- Noch keine App-Dateien, keine Implementierung, keine Builds und keine Actions gestartet.

## 9. Nächste Schritte

1. Licence_Studio und die zugehörigen Release-/Verifier-Projekte genauer untersuchen, um die konkrete Key-Funktion und die vier GitHub Secrets sicher zu identifizieren.
2. Bestehende Update-Infrastruktur prüfen und auf PEERfect übertragen, ohne Geheimnisse offenzulegen.
3. Technische Grundentscheidungen für Android-App, Signalisierung und direkte P2P-Verbindungen dokumentieren.
4. App-Grundgerüst und Projektstruktur planen.
5. Erst danach mit der Implementierung beginnen – Key-/Update-Grundlagen früh integrieren.
6. Messenger, Familienidentitäten, Berechtigungsmodell und P2P-Dateitransfers schrittweise umsetzen und dokumentieren.

## 10. Arbeitsstand dieses Handoffs

**Erledigt:** Repository geprüft, `development` angelegt, PEERfect-Konzept und feste P2P-Entscheidung dokumentiert.  
**Offen:** Detaillierte Prüfung des vorhandenen Key-Systems, der vier Secrets und der Update-Workflows; technische Architektur; App-Grundgerüst.  
**Wichtig:** Dieses Dokument nach jedem größeren Arbeitsschritt aktualisieren, damit ein neuer Chat nahtlos fortsetzen kann.
