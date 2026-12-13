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

Gefundenes Referenzprojekt: `firetvstick2k2-afk/Licence_Studio`, Branch `development`. Das Licence-Studio-Handoff beschreibt TSL1-Lizenz-Tokens mit ECDSA P-256 / SHA256withECDSA. Die README ist beim Schlüssel-Speicherort nicht mehr aktuell: Das Handoff dokumentiert inzwischen ein wiederherstellbares EC-Schlüsselpaar, dessen privater Schlüssel lokal AES-256-GCM-verschlüsselt gespeichert wird (Backupformat `LSK2`, PBKDF2-HMAC-SHA256 mit 600.000 Iterationen). Dieser Lizenzschlüssel ist ausdrücklich getrennt vom Android-APK-Signaturschlüssel. Die Backup-/Restore- und Wiederherstellbarkeit müssen vor Produktivnutzung geprüft werden.

Die vier GitHub Actions Secrets sind in den vorhandenen Workflows bestätigt:
- `ANDROID_KEYSTORE_BASE64`
- `ANDROID_KEYSTORE_PASSWORD`
- `ANDROID_KEY_ALIAS`
- `ANDROID_KEY_PASSWORD`

Sie dienen ausschließlich der APK-Release-Signierung, nicht der TSL1-Lizenzsignierung. Der Workflow dekodiert den Keystore temporär, signiert die APK und entfernt die temporäre Datei. Secret-Werte bleiben in GitHub und werden weder im Chat angefordert noch ins Repository geschrieben. Ob PEERfect denselben APK-Keystore verwenden soll, ist noch zu entscheiden.

**Schlüsselabweichung gefunden:** Das Licence-Studio-Handoff nennt einen öffentlichen Schlüssel-Kandidaten, der ausdrücklich nicht zum im Topf-Secret-Verifier eingebetteten Schlüssel passt. Der aktuelle Topf-Secret-Quellcode enthält wiederum einen konkreten X.509-Public-Key. Diese Diskrepanz darf nicht durch Raten oder stilles Austauschen behoben werden. Den Nutzer erst dann um den aktiven öffentlichen Schlüssel bitten, wenn PEERfects Verifier-Integration konkret vorbereitet wird. Niemals nach dem privaten Schlüssel fragen.

## 7. Updates

Updatefähigkeit von Beginn an mitplanen. Im bestehenden Topf-Secret-Workflow `.github/workflows/android-ci.yml` ist folgendes Muster vorhanden: JDK 17, Android SDK 36, Gradle 8.13, Release-Builds, Signaturprüfung mit `apksigner` und Veröffentlichung signierter APKs als GitHub-Release-Assets. Licence Studio nutzt einen manuellen `workflow_dispatch`-Release-Build mit temporärem Keystore, Signaturprüfung und Actions-Artefakt. Diese Muster sind Referenzen, keine bereits für PEERfect eingerichtete Updatefunktion. Vor Implementierung klären:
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

1. Licence_Studio-Key-Backup-/Restore-Status und den tatsächlich aktiven TSL1-Public-Key nachvollziehen; vorhandene Schlüsselabweichung auflösen, bevor ein Verifier eingebaut wird.
2. Klären, ob PEERfect denselben APK-Release-Keystore wie Topf Secret verwenden soll; die vier Secret-Namen sind bekannt, Secret-Werte bleiben ausschließlich in GitHub.
3. Technische Grundentscheidungen für Android-App, Signalisierung und direkte P2P-Verbindungen dokumentieren.
4. App-Grundgerüst und Projektstruktur planen; Paketname/Application ID vor dem ersten Android-Projektcommit festlegen.
5. Update-/Release-Pipeline mit signierten APKs, Signaturprüfung und nachvollziehbaren Releases einrichten, ohne unbeabsichtigt Actions auszulösen.
6. Lizenz-/Key-Funktion erst nach bestätigter öffentlicher Identität integrieren.
7. Messenger, Familienidentitäten, Berechtigungsmodell und P2P-Dateitransfers schrittweise umsetzen und dokumentieren.

## 10. Arbeitsstand dieses Handoffs

**Erledigt:** Repository geprüft, `development` angelegt, PEERfect-Konzept und feste P2P-Entscheidung dokumentiert. Vier APK-Signierungs-Secret-Namen in den Referenzprojekten bestätigt. Release-/Update-Workflows von Topf Secret und Licence Studio gesichtet. TSL1- und APK-Signaturschlüssel klar voneinander abgegrenzt.

**Offen:** Aktive TSL1-Schlüsselidentität und Backup-/Restore-Verifikation klären; Paketname/Application ID festlegen; PEERfect-Architektur und App-Grundgerüst ausarbeiten; Update-Pipeline planen. Noch keine App-Implementierung, Builds oder Actions gestartet.  
**Wichtig:** Dieses Dokument nach jedem größeren Arbeitsschritt aktualisieren, damit ein neuer Chat nahtlos fortsetzen kann.
