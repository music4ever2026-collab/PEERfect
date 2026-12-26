# PEERfect – Projektübergabe

**Stand:** 14.12.2026  
**Status:** Konzept- und Architekturvorbereitung  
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
- Verbindliche Android Application ID / Paketname: `de.vold3mort.peerfect` (altes CB-Rufzeichen des Nutzers).
- Repository bleibt während der Entwicklung öffentlich; der Nutzer möchte es nach Fertigstellung privat stellen. Öffentlicher Quellcode ist bis dahin einsehbar.

## 3. Messenger

Geplant sind Einzelchats, Gruppenchats, Kontakte, Einladungen und Ende-zu-Ende-verschlüsselte Kommunikation.

- Registrierung ausschließlich mit einem innerhalb PEERfect eindeutigen Anzeigenamen; Profilfoto und weitere Angaben freiwillig.
- Keine Pflicht-Telefonnummer, E-Mail-Adresse oder Klarnamenprüfung.
- Keine globale Namenssuche und kein zentrales oder frei browsbares Nutzerverzeichnis.
- Drei gleichberechtigte Kontaktwege: persönlicher QR-Code, persönlicher Einladungslink und lokale Geräteerkennung (NSD/mDNS, Wi-Fi Direct, optional Bluetooth RFCOMM).
- Jeder Kontaktweg verwendet dieselbe kryptografische Geräteidentitätsprüfung. Ein QR-Scan, Linkbesitz, Gerätename, IP-Adresse oder Bluetooth-Pairing allein begründet kein Vertrauen.
- Kontaktanfragen müssen vom Empfänger ausdrücklich angenommen oder abgelehnt werden. Nach Annahme wird der Kontakt lokal als „Freund“ oder „Familie“ kategorisiert.
- Gruppen können als öffentlich oder privat gekennzeichnet sein. Ohne zentrale Verzeichnisinfrastruktur gibt es keine globale Gruppensuche; Gruppenbeitritt erfolgt über konkrete Einladungen oder direkte lokale Wege.
- Gruppenrollen, Rechte und automatische Inhabernachfolge sind in den Ergänzungen dieses Handoffs dokumentiert.
- Keine automatische Freundschaft, Gruppenmitgliedschaft oder Freigabe privater Dateien durch das bloße Öffnen einer Einladung.


## 4. Dateifreigaben

- Jedes Familienmitglied besitzt einen eigenen Freigabebereich.
- Nutzer können eigene Ordner und Dateien frei organisieren (Explorer-Prinzip).
- In der Freigabeübersicht erscheinen Familienmitglieder und deren freigegebene Ordner/Dateien.
- Ordner öffnen, Dateien markieren, Mehrfachauswahl, Datei-/Ordnerdownload, Uploads und Dateiinformationen sind vorgesehen.
- Freigaben sind unabhängig vom Chatverlauf.
- Nicht ausdrücklich freigegebene Inhalte bleiben privat; es gibt keinen zusätzlichen Privat-Schalter.
- Freigabeoptionen:
  1. **ALLE freigeben** – alle Kontakte innerhalb des jeweils gewählten Freigabekontexts (z. B. Kontaktkreis oder Gruppe); genaue Reichweite und Umgang mit künftig hinzukommenden Kontakten noch festzulegen.
  2. **Personen auswählen** – nur ausdrücklich ausgewählte Kontakte.
- Der Eigentümer kontrolliert seine Freigaben und kann sie widerrufen.
- Fremde Freigaben dürfen nicht direkt weitergeteilt werden. Wer eine fremde Datei weitergeben möchte, lädt sie herunter und stellt seine eigene Kopie selbst bereit.
- Rechte für Anzeigen, Herunterladen, Hochladen und Löschen müssen je Ordner/Datei präzise modelliert werden.

## 5. Dateiübertragung – verbindliche Architekturentscheidung

**Ausschließlich direkte, verschlüsselte App-to-App-Übertragung.**

- Dateien bleiben auf dem Gerät ihres Eigentümers.
- Übertragung in nummerierten Blöcken mit Integritätsprüfung, lokal gespeichertem Fortschritt und sicherer Wiederaufnahme.
- Jeder Transfer läuft ausschließlich über eine vollständig authentisierte SecureSession.
- Erlaubte direkte Wege sind lokale Android-Verfahren (NSD/mDNS im selben WLAN, Wi-Fi Direct, optional Bluetooth RFCOMM) oder ein bereits bekannter und direkt erreichbarer Endpunkt.
- Ausgeschlossen sind zentraler PEERfect-Server, Verzeichnis, Signalisierungsdienst, STUN, TURN, Relay, Rendezvous, DHT, Bootstrap, Cloud-Fallback und zentrale Nachrichten-/Dateiwarteschlangen.
- QR-Code, Einladungslink oder lokales Discovery können notwendige Verbindungs-/Einladungsdaten direkt zwischen den Nutzern austauschen. Ein selbst gewählter externer Kanal darf nur ein statisches Einladungspaket teilen, niemals PEERfect-Nachrichten oder Dateien transportieren.
- Wenn keine direkte Verbindung möglich ist, wird gewartet; es gibt keinen Umweg über PEERfect oder fremde Dienste.
- Offline-Geräte können ihre lokalen Dateien nicht bereitstellen. Es gibt keinen zentralen Ersatzspeicher.
- Android-Hintergrundbetrieb muss über geeignete, sichtbare und systemkonforme Mechanismen geplant werden. Eine dauerhafte, unsichtbare 24/7-Erreichbarkeit darf nicht versprochen werden.

### Android-Hintergrundbetrieb – technische Einschränkung

Android garantiert nicht, dass eine App dauerhaft im Hintergrund erreichbar bleibt. Aktive, vom Nutzer gestartete Übertragungen sollen über die passende Android-Datentransfer-API bzw. einen zulässigen Foreground Service mit sichtbarer Benachrichtigung laufen. Die konkrete Service-Art und Wiederaufnahme-Strategie werden anhand der Ziel-Android-Version festgelegt. Android-Hintergrundbeschränkungen, Doze und Akkuoptimierungen bleiben zu berücksichtigen.

Referenzen:
- Android Foreground-Service-Typen: https://developer.android.com/develop/background-work/services/fgs/service-types
- Android Änderungen an Foreground Services: https://developer.android.com/develop/background-work/services/fgs/changes
- Android Optionen für Datentransfers im Hintergrund: https://developer.android.com/develop/background-work/background-tasks/data-transfer-options



## 6. Sicherheit, TSL1-Lizenzprüfung und Schlüssel

- Etablierte, geprüfte Kryptografie verwenden; keine eigene Kryptografie erfinden.
- Ende-zu-Ende-Verschlüsselung für Chats und Dateien.
- Geräte-/Identitätsbindung, sichere Schlüsselverwaltung und Autorisierung direkt am berechtigten Eigentümergerät innerhalb der authentisierten SecureSession.
- Widerruf stoppt künftige Zugriffe; bereits heruntergeladene Kopien lassen sich nicht zuverlässig fernlöschen.
- Keine absolute Sicherheit versprechen.

### TSL1 – bestätigter öffentlicher Prüfschlüssel

Der Nutzer hat den aktiven öffentlichen Prüfschlüssel direkt aus Licence Studio übermittelt und ausdrücklich als korrekt bestätigt. Der Fingerprint wurde zusätzlich unabhängig aus dem übermittelten Schlüsselmaterial berechnet und stimmt mit der Bestätigung überein.

- Algorithmus: ECDSA P-256
- Signaturverfahren: SHA256withECDSA
- Format: X.509 SubjectPublicKeyInfo (DER), Base64URL-kodiert
- SHA-256-Fingerprint des DER-Schlüsselmaterials: `58A59A289E60FBE234D062CD5B5B7880238229EA310366F4A17D84FCC8A91585`
- Öffentlicher Schlüssel (Base64URL):
  `MFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAEEO_8xiWBZLIQw--gBpf1Touzg5jPDJLbLHbHiRUlakcvVTgdEcqSBf3-wsU9pzvsF9yCpKZfz4lWWB4bj2LGnQ`

Dieser Schlüssel ist die bestätigte Vertrauensbasis für die spätere TSL1-Prüfung in PEERfect. Der private Lizenz-Signaturschlüssel wird niemals angefordert, veröffentlicht oder in PEERfect eingebettet.

**Abgrenzung zu Topf Secret:** Dort dokumentierte bzw. eingebettete Public Keys dürfen nicht ungeprüft übernommen oder mit diesem bestätigten Licence-Studio-Schlüssel verwechselt werden. Für PEERfect gilt ausdrücklich der oben bestätigte Schlüssel.

### Licence Studio – Referenz für das Lizenzsystem

Referenzprojekt: `firetvstick2k2-afk/Licence_Studio`, Branch `development`.

Das Licence-Studio-Handoff dokumentiert ein wiederherstellbares EC-Schlüsselpaar, dessen privater Schlüssel lokal AES-256-GCM-verschlüsselt gespeichert wird (Backupformat `LSK2`, PBKDF2-HMAC-SHA256 mit 600.000 Iterationen). Der Lizenzschlüssel ist ausdrücklich getrennt vom Android-APK-Signaturschlüssel. Backup-/Restore- und Wiederherstellbarkeit müssen vor Produktivnutzung des Ausstellungs-/Verwaltungsprozesses geprüft werden; die Verifikation des öffentlichen Schlüssels in PEERfect benötigt keinen privaten Schlüssel.

### Android-APK-Signierung – GitHub Secrets

Der Nutzer hat bestätigt, dass alle vier folgenden GitHub Actions Secrets in den Repository-Einstellungen von PEERfect eingetragen sind:

- `ANDROID_KEYSTORE_BASE64`
- `ANDROID_KEYSTORE_PASSWORD`
- `ANDROID_KEY_ALIAS`
- `ANDROID_KEY_PASSWORD`

Sie dienen ausschließlich der APK-Release-Signierung, nicht der TSL1-Lizenzsignierung. Secret-Werte bleiben ausschließlich in GitHub und werden weder im Chat angefordert noch ins Repository geschrieben. Ob dieselbe APK-Signaturidentität wie bei einer anderen App verwendet werden soll, ist eine getrennte Release-Entscheidung und darf nicht stillschweigend angenommen werden.

## 7. Updates

Updatefähigkeit von Beginn an mitplanen. In den Referenzprojekten existieren folgende Muster:
- Topf Secret: JDK 17, Android SDK 36, Gradle 8.13, Release-Builds, Signaturprüfung mit `apksigner` und Veröffentlichung signierter APKs als GitHub-Release-Assets.
- Licence Studio: manueller `workflow_dispatch`-Release-Build mit temporärem Keystore, Signaturprüfung und Actions-Artefakt.

Diese Muster sind Referenzen, keine bereits für PEERfect eingerichtete Updatefunktion. Vor Implementierung klären:
- Versions-/Release-Metadaten und Update-Prüfung.
- Signaturprüfung und Vertrauenskette.
- Sichere Verteilung und Installation unter Android (Android-Systembestätigung bzw. geeigneter offizieller Installationsweg).
- Keine privaten Signaturschlüssel in Git oder APK einbetten.
- Builds/Actions möglichst manuell auslösen, um unnötigen Verbrauch von GitHub-Actions-Minuten zu vermeiden.

## 8. Aktueller GitHub-Stand

- Repository wurde als öffentlich bestätigt.
- Default-Branch: `main`.
- Initialer Commit: `129277b77aefc2e934ac7260249c3566d4ff1bd2`.
- Branch `development` ist vorhanden und bleibt der einzige Arbeitsbranch.
- Vor der aktuellen Dokumentationsrunde geprüfter Stand von `development`: `b5e087723212db55453a277a43b3392bb88e9b70`.
- Neue Dokumentation zu Kontakten, Einladungen und Gerätewiederherstellung wurde anschließend auf `development` angelegt; siehe Ergänzung am Ende dieses Handoffs.
- Noch keine App-Dateien, keine Implementierung, keine Builds und keine Actions gestartet.

## 9. Nächste Schritte

1. Offene Sicherheitsentscheidungen der SecureSession gemeinsam festlegen.
2. Android Keystore + gegenseitiges TLS 1.3 + exaktes Geräte-Key-Pinning dokumentenbasiert und anschließend in einem isolierten Machbarkeitstest prüfen.
3. Kontakt-/Einladungsprotokoll und direkten Austausch aktueller Verbindungsparameter ohne Vermittlungsinfrastruktur spezifizieren.
4. Mehrgerätebetrieb, Schlüsselwechsel, Widerruf und Wiederherstellung abstimmen.
5. Gruppenrechte, automatische Inhabernachfolge und Ivy-Architektur mit der direkten Kommunikationsgrenze abgleichen.
6. Android-Hintergrundbetrieb und direkte Transportwege auf realen Geräten planen und später testen.
7. Erst nach Architekturfreigabe App-Grundgerüst und Implementierung auf `development` planen.
8. TSL1-Verifier mit dem bestätigten öffentlichen Schlüssel integrieren und gegen gültige, ungültige sowie manipulierte Tokens testen.
9. Update-/Release-Pipeline planen; Builds und Actions nur nach ausdrücklicher Freigabe.


## 10. Arbeitsstand dieses Handoffs

**Erledigt:** PEERfect-Konzept und direkte App-to-App-Vorgabe dokumentiert; zentrale Infrastruktur ausdrücklich ausgeschlossen; drei gleichberechtigte Kontaktwege (QR, persönlicher Link, lokale Geräteerkennung) festgelegt; ausdrückliche Kontaktannahme und kryptografische Geräteprüfung als gemeinsame Regel dokumentiert; Gruppenrollen, Inhabernachfolge, Ivy-Grundmodell und Dateirechte dokumentiert; TSL1-Public-Key bestätigt und Fingerprint unabhängig gegengeprüft; Android-APK-Signierung und TSL1-Schlüssel klar voneinander abgegrenzt; Ping- und Verbindungsmanager-Architektur dokumentiert; SecureSession-Sicherheitsentwurf angelegt.

**Offen:** SecureSession-Entscheidungen und Keystore/TLS-Machbarkeit; Einladungs-/Verbindungsprotokoll ohne Vermittlung; Mehrgerätebetrieb, Recovery und Widerruf; Android-Hintergrundbetrieb und reale Direktverbindungstests; Gruppen-/Ivy-Details; App-Grundgerüst; TSL1-Verifier; Update-/Release-Pipeline.

**Nicht durchgeführt:** Keine App-Implementierung, keine Builds, keine Tests und keine GitHub Actions gestartet.

**Wichtig:** Dieses Dokument nach jedem größeren Arbeitsschritt aktualisieren, damit ein neuer Chat nahtlos fortsetzen kann.



## Ergänzung vom 14.12.2026 – Automatische Nachfolge bei Austritt des Gruppeninhabers

Die Regel für den Austritt des Gruppeninhabers wird vereinfacht und ersetzt den zuvor beschriebenen verpflichtenden Übergabe-Dialog:

1. Verlässt der Gruppeninhaber die Gruppe, wird automatisch der dienstälteste noch aktive Administrator zum neuen Gruppeninhaber. Maßgeblich ist, wer von den verbleibenden Administratoren am längsten ununterbrochen Administrator der Gruppe ist.
2. Die automatische Übergabe wird den Gruppenmitgliedern transparent mitgeteilt. Die Gruppe, ihre Mitglieder, Nachrichten und Einstellungen bleiben bestehen.
3. Möchte der ausgewählte Administrator die Verantwortung nicht übernehmen, kann er die Inhaberschaft an einen anderen bestehenden Administrator übertragen. Die Übergabe wird den Mitgliedern ebenfalls angezeigt.
4. Gibt es keinen weiteren Administrator, wird ein verbleibendes Gruppenmitglied gefragt, ob es die Inhaberschaft übernehmen möchte. Ohne eine übernehmende Person wird die Gruppe nicht stillschweigend mit einem verantwortungslosen Inhaberstatus weitergeführt; der Austritt muss zunächst geklärt werden.
5. Verlässt ein Gruppeninhaber die Gruppe, endet seine Mitgliedschaft erst zusammen mit der erfolgreichen Nachfolge. Die Gruppe wird nicht allein wegen des Austritts des bisherigen Inhabers gelöscht.
6. Verlässt das letzte Mitglied die Gruppe, wird sie aufgelöst.
7. Die Möglichkeit jedes Mitglieds, eine Gruppe selbstständig zu verlassen, bleibt bestehen. Der Inhaber-Austritt löst lediglich die festgelegte Nachfolgeregel aus.
8. Die Rechte des bisherigen Inhabers enden mit seinem Austritt. Der neue Inhaber erhält die Inhaberrechte; bestehende Administratoren behalten ihre Administratorrechte.

**Begriffe:** Der Gruppeninhaber trägt die letzte Verantwortung und erhält die Inhaberrechte. Administratoren unterstützen die Verwaltung. Die automatische Nachfolge betrifft nur die Inhaberschaft und verändert nicht die persönlichen Datei- und Ordnerrechte der Mitglieder.

**Status:** Produktentscheidung abgeschlossen; technische Umsetzung und UI bleiben offen.


## Ergänzung vom 14.12.2026 – Gruppenrechte als einfaches Standardmodell und PEERfect Security Bot „Ivy“

Der Nutzer hat die Ausgestaltung der Gruppenrechte ausdrücklich an die Konzeption delegiert. Ziel ist ein vollständiges, leicht verständliches Grundmodell, das später bei Bedarf erweitert werden kann. Technische Einzelberechtigungen sollen nicht in der normalen Oberfläche sichtbar werden.

### Rollen

- **Gruppeninhaber:** Eine Person pro Gruppe. Hat die vollständige Gruppenverwaltung, ernennt/entfernt Administratoren, überträgt die Inhaberschaft und kann die Gruppe endgültig löschen.
- **Administrator:** Unterstützt die Gruppenverwaltung und Moderation. Darf Gruppeninformationen verwalten, Mitglieder hinzufügen/entfernen, Nachrichten moderieren und Ivy-Einstellungen verwalten. Darf keine Administratoren ernennen/entfernen, die Inhaberschaft übertragen oder die Gruppe endgültig löschen.
- **Mitglied:** Kann die Gruppe normal nutzen, Nachrichten senden und an der Unterhaltung teilnehmen. Jedes Mitglied kann jederzeit selbstständig austreten.

### Sinnvolle Standardrechte

| Aktion | Mitglied | Administrator | Inhaber |
|---|---:|---:|---:|
| Gruppennachrichten lesen und schreiben | Ja | Ja | Ja |
| Bilder/Dateien im Gruppenchat teilen | Ja | Ja | Ja |
| Auf Nachrichten reagieren/antworten | Ja | Ja | Ja |
| Eigene Nachrichten löschen | Ja | Ja | Ja |
| Gruppenname, Bild und Beschreibung ändern | Nein | Ja | Ja |
| Mitglieder einladen/hinzufügen | Nach Gruppeneinstellung | Ja | Ja |
| Mitglieder entfernen | Nein | Ja | Ja |
| Nachrichten anderer Mitglieder moderieren/löschen | Nein | Ja | Ja |
| Mitglieder zeitweise stummschalten | Nein | Ja | Ja |
| Ivy und Moderationseinstellungen verwalten | Nein | Ja | Ja |
| Administratoren ernennen/entfernen | Nein | Nein | Ja |
| Inhaberschaft übertragen | Nein | Nein | Ja |
| Gruppe endgültig löschen | Nein | Nein | Ja |
| Gruppe selbst verlassen | Ja | Ja | Ja, mit geregelter Nachfolge |

Der Inhaber kann zusätzlich mit einem einfachen Schalter festlegen, ob alle Mitglieder oder nur Administratoren neue Mitglieder einladen dürfen. Administratorrechte sind bewusst begrenzt; sensible Eigentümeraktionen bleiben beim Inhaber. Der Inhaber kann weitere Gruppenrechte in verständlicher Form anpassen, ohne eine technische Berechtigungsmatrix bedienen zu müssen.

### PEERfect Security Bot – Ivy

**Produktentscheidung:** Ivy wird als optionales, virtuelles Gruppenmitglied vorgesehen. Der Gruppeninhaber kann Ivy bereits beim Erstellen einer Gruppe hinzufügen oder später aktivieren. Das eigenständige, vom Nutzer ausgewählte Roboterbild mit blauem Schutzschild ist Ivys vorgesehener Avatar. Der Name „Ivy“ ist vorläufiger Produkt-/Arbeitsname; vor öffentlicher Vermarktung ist eine Markenprüfung vorgesehen.

**Aufgabe:** Ivy unterstützt einen respektvollen Umgang und kann nach den Regeln der jeweiligen Gruppe Beleidigungen, persönliche Angriffe und Spam erkennen. Die Erkennung muss Kontext berücksichtigen; einzelne Wörter dürfen nicht ohne Kontext automatisch als Verstoß gewertet werden.

**Einfache Standardkonfiguration:**
1. Erster erkannter Verstoß: freundlicher Hinweis.
2. Zweiter erkannter Verstoß: deutliche Verwarnung.
3. Dritter erkannter Verstoß: automatische Stummschaltung für 60 Minuten.
4. Weitere Verstöße: Administratoren werden informiert; weitere Maßnahmen entscheiden Menschen.

Als Standard zählt Ivy Verstöße je Mitglied innerhalb eines rollierenden 24-Stunden-Fensters. Nach 24 Stunden ohne weiteren Verstoß verfällt die Verwarnungsserie. Administratoren können eine Stummschaltung aufheben oder verlängern. Ivy darf niemanden aus der Gruppe werfen, keine dauerhaften Strafen verhängen und keine Administrator-/Inhaberrechte ändern. Gruppeninhaber und Administratoren können Ivy deaktivieren und ihre Regeln anpassen.

**Transparenz und Verschlüsselung:** Ivy darf ausschließlich Nachrichten und Gruppenereignisse der Gruppe auswerten, in der sie aktiviert wurde. Sie erhält keinerlei Zugriff auf private Einzelchats, persönliche Dateibereiche oder nicht freigegebene Dateien. Alle Gruppenmitglieder müssen klar erkennen können, dass Ivy aktiv ist und Gruppeninhalte zum Zweck der Moderation analysiert werden. Da PEERfect Ende-zu-Ende-Verschlüsselung vorsieht, darf der Signalisierungsdienst keine Klartexte zur Bot-Analyse erhalten. Die konkrete technische Umsetzung muss eine vertrauenswürdige, verschlüsselte Bot-Teilnahme bzw. lokale/on-device Moderation gewährleisten und darf keine heimliche Server-Entschlüsselung einführen. Ob dafür ein lokales Modell, regelbasierte Erkennung oder eine Kombination verwendet wird, ist anhand Geräteanforderungen und Datenschutz zu entscheiden. Bei Nichterreichbarkeit des Moderationsprozesses darf keine unzuverlässige oder doppelte Sanktion entstehen; Ereignisse müssen eindeutig und nachvollziehbar verarbeitet werden.

**Protokollierung:** Gruppenmitglieder erhalten eine verständliche Mitteilung über Verwarnungen und Stummschaltungen. Administratoren können die Moderationsereignisse und den Grund nachvollziehen. Protokolle enthalten nur notwendige Informationen und sind auf die jeweilige Gruppe beschränkt.

**Wichtig:** Ivy ist eine Unterstützung, kein autonomer Gruppenrichter. Ein endgültiger Ausschluss bleibt immer eine menschliche Entscheidung durch Inhaber/Administratoren.

**Status:** Produktgrundmodell und gewünschtes Verhalten festgelegt; UI, technische Architektur, Erkennungsqualität, Datenschutzdetails und Umsetzung bleiben offen. Noch keine App-Implementierung, Builds oder GitHub Actions gestartet.


## Ergänzung vom 14.12.2026 – Dateifreigaben und Ordnerrechte

Das vollständige Produktgrundmodell ist in [docs/FREIGABEN_UND_DATEIRECHTE.md](FREIGABEN_UND_DATEIRECHTE.md) dokumentiert.

**Festgelegt:**
- Jeder Nutzer besitzt einen persönlichen lokalen Dateibereich; alles ist standardmäßig privat.
- Freigaben erfolgen gezielt an ausgewählte Personen oder eine konkret ausgewählte Gruppe. „Alle freigeben“ gilt nur innerhalb des gewählten Kontexts.
- Bei Gruppenfreigaben erhalten neue Mitglieder standardmäßig keinen automatischen Zugriff; eine ausdrückliche Option kann künftige Gruppenmitglieder einschließen.
- Drei Empfängerrechte: Ansehen und Herunterladen sind standardmäßig erlaubt; Hochladen ist standardmäßig deaktiviert. Ein Löschrecht für Empfänger existiert grundsätzlich nicht – ausschließlich der Eigentümer darf eigene Originaldateien und Ordner löschen.
- Ordnerrechte werden standardmäßig vererbt; individuelle Ausnahmen sind möglich, dürfen übergeordnete Grenzen aber nicht umgehen.
- Fremde Freigaben dürfen nicht weitergeteilt werden. Gruppenrollen gewähren keinen Zugriff auf persönliche Dateien.
- Uploads werden als neue Dateien direkt auf dem Gerät des Zielordner-Eigentümers gespeichert; kein stilles Überschreiben.
- Empfänger können fremde Originaldateien und Ordner niemals löschen; diese Funktion wird weder angeboten noch technisch unterstützt. Nur der Eigentümer löscht eigene Originale.
- Widerruf stoppt zukünftige Zugriffe, kann bereits heruntergeladene Kopien aber nicht zurückholen.
- Transfers bleiben ausschließlich direkt, verschlüsselt und P2P; kein Cloudspeicher, kein TURN und kein Relay. Offline-Geräte führen zu wartenden/pausierten Transfers.

**Offen:** Technische Protokolle für Berechtigungsprüfung, Gerätebindung, Widerruf und Wiederaufnahme; Android-Speicherstrategie; Papierkorb; UI-Details und konkrete WebRTC-Bibliothekswahl.

**Noch nicht umgesetzt:** Keine App-Dateien oder Datenmodelle, keine Builds und keine GitHub Actions gestartet.


## Ergänzung vom 14.12.2026 – Löschverbot für Empfänger

Verbindliche Klarstellung des Nutzers: **Empfänger dürfen in PEERfect niemals Dateien oder Ordner des Eigentümers löschen.** Es gibt dafür keine Schaltfläche, kein Recht und keine technische Freigabemöglichkeit – auch nicht für Gruppenmitglieder oder Administratoren. Ausschließlich der Eigentümer kann eigene Originale löschen oder in den Papierkorb verschieben. Empfänger dürfen bei ausdrücklich erteilter Upload-Berechtigung Dateien in den dafür freigegebenen Upload-Ordner senden. Die Upload-Berechtigung erlaubt ausschließlich das Hinzufügen eigener Dateien und niemals das Ändern, Überschreiben oder Entfernen vorhandener Inhalte.

Das Dateifreigabemodell hat damit drei Empfängerrechte: Ansehen, Herunterladen und optional Hochladen. Löschen ist eine alleinige Eigentümerfunktion und keine Empfängerberechtigung.


## Ergänzung vom 14.12.2026 – Kontakte, Einladungen und Gerätewiederherstellung

Das neue Konzeptdokument [docs/KONTAKTE_EINLADUNGEN_GERAETE.md](KONTAKTE_EINLADUNGEN_GERAETE.md) hält den nächsten Produktbaustein fest.

**Kontakte**
- Gezielte Suche nach eindeutigem Anzeigenamen bleibt bestehen; kein öffentliches Nutzerverzeichnis.
- Suchtreffer zeigen nur Anzeigename und optionales Profilbild.
- Eine Freundschaft entsteht ausschließlich nach Annahme der Anfrage durch den Empfänger.
- Die private Kontaktkategorie „Freund“ oder „Familie“ wird vom jeweiligen Nutzer selbst festgelegt.
- Blockieren und Schutz vor doppelten Anfragen sind vorgesehen.

**Einladungen**
- Persönliche Kontakteinladung und Gruppeneinladung sind strikt getrennt.
- Kontaktlink/QR-Code löst höchstens eine Freundschaftsanfrage aus; er stellt keine Freundschaft her.
- Gruppeneinladung zeigt eine Vorschau und führt nach bewusstem Beitritt direkt in die Gruppe, ohne zusätzliche Annahmerunde.
- Einladungen sind zweckgebunden, kryptografisch zufällig, zeitlich begrenzt und widerrufbar. Mehrfachverwendung einer Gruppeneinladung ist eine bewusste Option; Standardvorschlag ist einmalige Nutzung.
- Keine Einladung öffnet automatisch private Chats oder persönliche Dateibereiche.

**Geräte**
- Jedes Gerät erhält eine eigene Geräte-ID und eigene Geräteschlüssel.
- Empfohlener Gerätewechsel: neues Gerät zeigt kurzlebigen QR-Code; ein bereits vertrauenswürdiges Gerät scannt und bestätigt die Kopplung. Das neue Gerät erzeugt eigene Schlüssel; private Geräteschlüssel werden nicht ungeschützt kopiert.
- Eine Übersicht „Meine Geräte“ erlaubt das Entfernen bzw. Sperren verlorener Geräte.
- Widerruf blockiert zukünftige Sitzungen und Schlüsselverteilung. Bereits gespeicherte Inhalte können nicht zuverlässig fern gelöscht werden.

**Wiederherstellung**
- Ohne E-Mail/Telefonnummer kann eine sichere Wiederherstellung nach Verlust aller Geräte nur mit einem vorher vorbereiteten Geheimnis funktionieren.
- Vorgesehen ist ein freiwilliges, vom Nutzer selbst aufzubewahrendes Wiederherstellungspaket. Es ist keine Pflichtangabe bei der Registrierung.
- Ohne vertrauenswürdiges Gerät und ohne gültiges Wiederherstellungspaket ist eine sichere Wiederherstellung nicht möglich; dann muss ein neues Konto erstellt werden. Keine Support-Hintertür und kein unsicherer Reset über den Anzeigenamen.
- Konkrete Kryptobibliotheken, Schlüsselableitung und Wiederherstellungsformat benötigen vor Implementierung ein Sicherheitsreview.

**Status:** Produktabläufe als Entwurf dokumentiert; noch nicht abschließend freigegeben sind Tokenlaufzeiten/Mehrfachverwendung, Wiederherstellungsformat, kryptografische Details, Missbrauchsschutz von Einladungen und lokalen Kontaktanfragen und E2EE-Schlüsselwechsel beim Gerätewiderruf. Keine App-Implementierung, Builds oder GitHub Actions gestartet.

**Nächste Schritte:** Konzept gemeinsam finalisieren; danach Token-/Geräte-/Wiederherstellungs-Datenmodell und Sicherheitsarchitektur ausarbeiten. Erst anschließend Implementierung planen.




## Verbindliche Architekturänderung vom 14.12.2026 – vollständig dezentrale App-zu-App-Kommunikation

Der Nutzer hat die bisherige Planung eines zentralen PEERfect-Signalisierungs-/Vermittlungsdienstes ausdrücklich verworfen. **PEERfect soll ausschließlich direkt von App zu App kommunizieren.** Es wird keine eigene zentrale PEERfect-Infrastruktur betrieben.

Diese Entscheidung hat Vorrang vor allen älteren Abschnitten dieses Handoffs, die Namenssuche, zentrale Kontaktvermittlung, serverseitige Einladungsprüfung oder einen Signalisierungsdienst vorsehen.

### Verbindliche Leitplanken
- Keine zentrale PEERfect-Kontakt- oder Namensdatenbank und keine globale Namenssuche.
- Kein PEERfect-Server für Signalisierung, Kontoauflösung, Kontaktvermittlung oder Gruppenverzeichnis.
- Kein TURN, kein Relay, kein Cloudspeicher und kein automatischer Verbindungs-Fallback über Drittserver.
- Nachrichten, Dateien, Kontaktanfragen und Gruppenkommunikation sollen direkt zwischen den beteiligten Apps/Geräten übertragen werden.
- Ist keine direkte Verbindung möglich, bleibt die Kommunikation ausstehend bzw. der Transfer pausiert. Die App erklärt das Problem und bietet eine lokale Verbindungsdiagnose mit verständlichen Lösungsvorschlägen. Sie weicht nicht auf einen Server oder Relay aus.
- Die technische Machbarkeit und das konkrete Protokoll müssen noch geprüft werden. Insbesondere können NAT, Firewalls, wechselnde IP-Adressen und nicht erreichbare Geräte direkte Verbindungen verhindern. Eine Zustellung bei offline befindlichen Geräten wird ohne Zwischenspeicher nicht versprochen.

### Kontakteinladung: Link und QR-Code
- Jeder Nutzer kann einen persönlichen Sichtbarkeits-/Kontakteinladungslink erzeugen und über einen selbst gewählten Kanal weitergeben, z. B. E-Mail oder Messenger.
- Als zweite Möglichkeit kann derselbe Einladungsinhalt als QR-Code angezeigt und direkt gescannt werden.
- Link und QR-Code sind zwei Darstellungen derselben persönlichen Einladung.
- Wer den Link/QR-Code erhält, kann höchstens eine Kontaktanfrage stellen. **Der Link allein erzeugt niemals eine Freundschaft.** Der Empfänger muss jede Anfrage ausdrücklich annehmen oder ablehnen.
- Ein weitergeleiteter Link kann von Dritten verwendet werden; deshalb bleibt die Annahme durch den Empfänger zwingend.
- Der Ersteller soll einen Link widerrufen und einen neuen erzeugen können. Ablaufzeit und Wiederverwendung sind noch festzulegen.
- Einladungslink/QR darf die Einstellung „Für niemanden sichtbar“ nicht umgehen. Die konkrete Regel, wie ein Nutzer trotz vollständiger Unsichtbarkeit freiwillig einen persönlichen Einladungslink bereitstellen kann, muss vor Implementierung präzisiert werden: aktive, bewusste Freigabe eines Einladungstokens ist von allgemeiner Auffindbarkeit strikt zu trennen.

### Verbindungsdiagnose
- Die App soll erkennen bzw. eingrenzen, ob eine direkte Verbindung an lokaler Netzwerksituation, NAT, Firewall, VPN oder fehlender Erreichbarkeit scheitert, soweit dies technisch zuverlässig möglich ist.
- Die Diagnose erklärt das Ergebnis in einfacher Sprache und bietet passende Schritte an (z. B. anderes Netzwerk testen, WLAN/Mobilfunk wechseln, VPN-Einfluss prüfen).
- Die Diagnose darf keine Verbindung über PEERfect- oder fremde Relay-/Vermittlungsdienste herstellen.
- VPN-Unterstützung ist derzeit nur ein theoretischer Testfall und kein eigener Entwicklungsumfang.

### Folgen für ältere Produktideen
- Die frühere gezielte Namenssuche ist verworfen; Kontaktaufnahme erfolgt über bewusst geteilte persönliche Links oder QR-Codes.
- Eine globale Suche nach öffentlichen Gruppen ist ohne zentrale Verzeichnisinfrastruktur nicht Bestandteil des aktuellen Architektur-Zielbilds. Wie öffentliche/private Gruppen ohne Verzeichnis auffindbar bzw. einladbar sind, bleibt zu spezifizieren.
- Bestehende bestätigte Kontakte und Gruppenmitgliedschaften bleiben als lokale, kryptografisch abgesicherte Beziehungen erhalten; das genaue Synchronisations- und Wiederherstellungsmodell muss dezentral entworfen werden.
- Die früher empfohlene WebRTC-/STUN-/Signalisierungsarchitektur ist nicht freigegeben. Ein Protokoll darf nur verwendet werden, wenn der Verbindungsaufbau ohne zentrale Signalisierung und ohne Relay tatsächlich funktioniert. WebRTC kann daher nicht ungeprüft als Lösung übernommen werden.

### Noch offene technische Kernfragen
1. Wie tauschen zwei Apps Verbindungsparameter (z. B. Angebot/Antwort, Schlüssel-Fingerprints und Netzwerkadressen) aus, wenn kein Signalisierungsserver existiert? Mögliche manuelle Wege wie QR-Code, Datei oder Copy/Paste sind zu prüfen.
2. Wie funktioniert ein geteilter Kontaktlink, wenn die Ziel-App gerade offline ist, ohne Anfrage- oder Klartextdaten bei einem Dienst zwischenzuspeichern?
3. Wie werden Schlüsselidentität, Kontaktannahme, Widerruf, Blockieren und Replay-Schutz rein zwischen Geräten geprüft?
4. Wie werden Gruppenmitgliedschaften, Rollen, Ivy-Ereignisse und Gruppen-Schlüsselwechsel dezentral verwaltet?
5. Wie werden Gerätewechsel und Wiederherstellung ohne zentrale Konten-/Schlüsselverwaltung umgesetzt?
6. Welche direkten Netzwerkverfahren funktionieren auf Android über WLAN und Mobilfunk ohne Relay, und wie erkennt die App deren Grenzen?
7. Wie wird die Diagnose implementiert, ohne unnötige Netzwerkdaten zu sammeln?

**Status:** Architekturentscheidung und Kontakt-Einladungsprinzip bestätigt; Protokoll, Offline-Verhalten, Gruppenverteilung, Schlüsselverwaltung und Verbindungsdiagnose noch offen. Keine App-Implementierung, Builds oder GitHub Actions gestartet.


## Verbindliche Ergänzung vom 14.12.2026 – drei gleichberechtigte Kontaktwege

Der Nutzer hat festgelegt, dass PEERfect alle drei folgenden Möglichkeiten zum Hinzufügen eines Kontakts anbieten soll. Sie stehen gleichberechtigt zur Wahl; der Nutzer entscheidet je nach Situation selbst.

1. **QR-Code – persönlicher Kontakt vor Ort:** Eine Person zeigt ihren persönlichen Kontakteinladungs-QR-Code, die andere scannt ihn. Der QR-Code überträgt die für die Einladung und den kryptografischen Erstkontakt benötigten Daten. Das Scannen allein begründet keine Freundschaft. Die empfangende Person prüft die angezeigte Kontaktanfrage und nimmt sie ausdrücklich an oder lehnt sie ab.
2. **Einladungslink – Kontakt auf Distanz:** Ein persönlicher Kontakteinladungslink kann über einen selbst gewählten externen Kanal geteilt werden, beispielsweise E-Mail oder einen anderen Messenger. Beim Öffnen zeigt PEERfect die Kontaktanfrage; auch hier entsteht eine Freundschaft ausschließlich nach ausdrücklicher Annahme. Der externe Kanal dient nur dem Teilen des Einladungspakets, niemals als PEERfect-Nachrichten-, Datei- oder Relay-Dienst.
3. **Lokale Geräteerkennung – Geräte in der Nähe:** PEERfect kann nach anderen PEERfect-Geräten in der lokalen Umgebung suchen, beispielsweise im selben WLAN oder – sofern Android-Gerät, Berechtigungen und Implementierung es zulassen – über Bluetooth/Nearby-Verfahren. Der Nutzer wählt das gewünschte Gerät aus. Beide Seiten müssen den Kontakt-/Kopplungsvorgang bewusst bestätigen; bloße Sichtbarkeit in der Gerätesuche erzeugt keine Freundschaft.

**Gemeinsame Sicherheits- und Architekturregeln:**
- Alle drei Wege sind nur alternative Wege zum Anbahnen eines Kontakts. Für jeden Weg gelten dieselbe kryptografische Identitätsprüfung und dieselbe ausdrückliche Annahme/Ablehnung.
- Keine automatische Freundschaft, keine automatische Gruppenmitgliedschaft und keine Freigabe privater Chats oder Dateien.
- Keine PEERfect-Zentralserver, kein zentrales Verzeichnis, keine zentrale Signalisierung, kein TURN-/Relay-Dienst und kein Cloud-Zwischenspeicher.
- Nach dem Austausch der notwendigen Einladungs- und Verbindungsdaten versuchen die Apps eine direkte, verschlüsselte App-zu-App-Verbindung. Ist das Gegenüber offline oder technisch nicht direkt erreichbar, wird nicht über einen Server ausgewichen. PEERfect zeigt den Status verständlich an und kann die Verbindung später erneut versuchen, sobald die Geräte wieder erreichbar sind.
- QR-Code und lokale Erkennung sind besonders für Begegnungen vor Ort gedacht. Der Einladungslink ist besonders für räumlich getrennte Personen gedacht. Keine Methode garantiert eine erfolgreiche Internetverbindung: NAT, Carrier-Grade-NAT, Firewalls, VPNs, wechselnde Netzwerkadressen und Android-Hintergrundbeschränkungen können direkte Verbindungen verhindern.
- Die lokale Geräteerkennung ist vor Implementierung auf Android hinsichtlich WLAN-/Bluetooth-Berechtigungen, Betriebssystemversionen, Energieverbrauch und tatsächlicher Gerätekompatibilität zu prüfen.
- Der persönliche Einladungslink/QR darf die Einstellung „Für niemanden sichtbar“ nicht stillschweigend umgehen. Die gesonderte Frage, ob und wie ein Nutzer trotz dieser Einstellung einen einzelnen Einladungstoken bewusst aktiv freigeben kann, bleibt weiterhin offen und muss separat entschieden werden.

**UI-Vorschlag:** Auf der Kontaktseite werden drei verständlich beschriftete Aktionen angeboten: „Per QR-Code verbinden“, „Einladungslink teilen“ und „Geräte in der Nähe finden“. Jede Aktion erhält eine kurze Erklärung, wann sie sinnvoll ist. Keine der drei Optionen wird als technisch zuverlässiger oder garantiert erfolgreich dargestellt, bevor sie praktisch getestet wurde.

**Status:** Produktentscheidung für alle drei gleichberechtigten Kontaktwege samt Grundverhalten bestätigt. Konkrete Android-Verfahren, Handshake-/Verbindungsprotokoll, Offline-Verhalten und Sicherheitsprüfung bleiben technische Prüfaufgaben. Keine App-Implementierung, Builds oder GitHub Actions gestartet.


## Verbindliche Konzeptkorrektur vom 14.12.2026 – Kontaktauffindbarkeit und Präsenzstatus

Es gibt keine öffentliche Nutzersuche und kein globales Nutzerverzeichnis. Kontakte werden ausschließlich über die bestätigten Wege QR-Code, persönlichen Einladungslink oder lokale Geräteerkennung hinzugefügt. Die eigene Kontaktliste enthält nur bereits bestätigte Kontakte.

Die einzigen Präsenzwerte sind:
- **Online**
- **Beschäftigt**
- **Unbekannt**

Online und Beschäftigt dürfen nur nach einer frischen, authentisierten direkten Ping-Antwort angezeigt werden. Keine Antwort, Timeout, veralteter Endpunkt, Netzwerkwechsel, Hintergrundbeschränkung oder ausgeschaltetes/nicht erreichbares Gerät bedeutet ausschließlich Unbekannt. „Als Offline anzeigen“ ist eine Privatsphäre-Einstellung und zeigt anderen ebenfalls ausschließlich Unbekannt. Es gibt keinen Offline-Status und keine Zuletzt-online-Information bei verborgenem Status.

Ein persönlicher Statustext ist optional. Er darf keine verborgenen Präsenz- oder Aktivitätsinformationen offenlegen.


## Ergänzung vom 14.12.2026 – Persönliche automatische Antworten mit Ivy

Geplant ist eine optionale Funktion **„Automatische Antworten mit Ivy“**. Jeder Nutzer kann beliebig viele eigene Antworttexte mit Namen/Vorlagen anlegen, bearbeiten und löschen. Beispiele: Schlafenszeit, Arbeit, beschäftigt, Urlaub, unterwegs oder eine vollständig frei formulierte Antwort. Ivy ist die Absenderin; der Inhalt stammt vom Nutzer.

- Antworten können manuell aktiviert/deaktiviert werden.
- Optionale Zeitpläne und Ablaufzeiten sind vorgesehen.
- Eine automatische Antwort soll nicht bei jeder eingehenden Nachricht erneut gesendet werden; eine Begrenzung pro Kontakt/Zeitraum ist vorgesehen, konkrete Intervalle sind offen.
- Gruppenverhalten wird getrennt geregelt, damit keine ungefragten Antworten auf jede Gruppennachricht erfolgen.
- Keine automatische Antwort darf nicht freigegebene private Informationen offenlegen.
- Keine Server-/Relay-Antwort und keine Zwischenspeicherung: Antworten sind nur möglich, wenn die direkte Geräteverbindung und die App-/Android-Hintergrundbedingungen es zulassen. Sofortige Erreichbarkeit bei ausgeschaltetem oder nicht erreichbarem Gerät darf nicht versprochen werden.

**Noch offen:** Ob persönliche Statusnachrichten und automatische Antworten bei „Als Offline anzeigen“ ebenfalls verborgen bzw. standardmäßig deaktiviert werden. Diese Wechselwirkung muss vor der Implementierung eindeutig und datenschutzfreundlich festgelegt werden.

Details: [docs/STATUS_UND_AUTOMATISCHE_ANTWORTEN.md](STATUS_UND_AUTOMATISCHE_ANTWORTEN.md)

**Status:** Produktgrundidee für Anwesenheitsstatus, persönliche Statusnachrichten und selbst verfasste Ivy-Antworten aufgenommen. Detailregeln und technische Android-Umsetzung offen. Keine App-Implementierung, Builds oder GitHub Actions gestartet.


## Ergänzung vom 14.12.2026 – Benachrichtigungen und Anrufe

Das Konzept ist in [docs/BENACHRICHTIGUNGEN_UND_ANRUFE.md](BENACHRICHTIGUNGEN_UND_ANRUFE.md) ausgearbeitet.

Verbindliche Planungsrichtung:
- Benachrichtigungen werden für Einzelchats, Gruppen, gezielte Erwähnungen, Anrufe, verpasste Anrufe und wichtige Sicherheitsereignisse getrennt behandelt.
- Nutzer erhalten globale Einstellungen für Ton, Vibration, Nachrichtenvorschau und Nicht-stören sowie einfache Einstellungen pro Kontakt/Gruppe.
- Stummschalten ist keine Blockierung. Blockieren bleibt eine getrennte Sicherheitsfunktion.
- „Beschäftigt“ blockiert nicht automatisch Nachrichten oder Anrufe. „Als Offline anzeigen“ verbirgt Online-/Zuletzt-online-Informationen, ist aber keine Blockierung.
- Erste Anruf-Ausbaustufe: direkte 1:1-Sprachanrufe. Video- und Gruppenanrufe sind spätere Ausbaustufen.
- Anrufe erhalten Annehmen/Ablehnen, Mikrofon stummschalten, Lautsprecher/Bluetooth-Audio, Beenden, Anrufverlauf und Rückruf.
- Keine automatische Gesprächsaufzeichnung, kein Medienrelay, kein TURN und keine Cloud-Zwischenspeicherung.
- Ivy-Autoantworten nehmen niemals automatisch Anrufe an oder lehnen sie ab.
- Die Android-Systemregeln für Benachrichtigungen und Berechtigungen werden respektiert.

**Wichtige technische Grenze:** Ohne zentralen Push-/Signalisierungsdienst kann PEERfect ein ausgeschaltetes, vollständig beendetes oder nicht direkt erreichbares Gerät nicht zuverlässig aus der Ferne wecken. Sofortige Zustellung/Anrufbarkeit darf nicht versprochen werden. Direkte Verbindungsstrategie und Android-Hintergrundverhalten müssen vor Implementierung praktisch validiert werden. Wenn keine direkte Verbindung möglich ist, gibt es keinen Relay-Fallback.

**Status:** Produktumfang und empfohlene erste Ausbaustufe dokumentiert; Protokoll, Hintergrundverhalten und Android-Konformität bleiben technische Prüfaufgaben. Keine App-Implementierung, Builds oder GitHub Actions gestartet.


## Ergänzung vom 14.12.2026 – Sicherheit und Privatsphäre der Einzelchats

Das Konzept ist in [docs/SICHERHEIT_UND_PRIVATSPHAERE_EINZELCHATS.md](SICHERHEIT_UND_PRIVATSPHAERE_EINZELCHATS.md) ausgearbeitet. Es umfasst E2EE und Geräteidentität, Schlüsselwechsel/Widerruf, Nachrichtenstatus, Lesebestätigungen, lokale Pending-Warteschlange, regelmäßige Onlineabfrage aller Kontakte, Status „Unbekannt“, Löschen, Blockieren/Melden, Weiterleitungen, Screenshots und lokale Chatdaten.

**Verbindliche Nutzerentscheidung zur Erreichbarkeit:** PEERfect soll alle bestätigten Kontakte regelmäßig prüfen – unabhängig davon, ob Pending-Nachrichten existieren. Das Intervall soll auswählbar sein (z. B. 10 Sekunden, 30 Sekunden, 1 Minute, 5 Minuten oder eigene Zeit). Pending-Nachrichten bleiben lokal beim Absender und werden bei erfolgreicher direkter Verbindung übertragen. Ein fehlgeschlagener Direktversuch ist kein Beweis für Offline; bei NAT/CGNAT, Firewall oder fehlender direkter Route wird „Unbekannt“ statt eines erfundenen Offline-Status angezeigt. Android kann Hintergrundprüfungen verzögern oder begrenzen; die gewählte Frequenz ist daher keine Garantie für sekundengenaue Ausführung.

**Einzelchat-Sicherheitsleitplanken:** Keine zentrale Nachrichtenablage, kein Relay, keine Cloud-Sicherung. Lesebestätigungen sollen abschaltbar sein. Löschfunktionen müssen klar zwischen lokalem Löschen und einer nicht garantierbaren Löschung beim Empfänger unterscheiden. Blockieren ist getrennt von Stummschalten. Meldungen erfolgen nicht heimlich an einen Server. Screenshots können nicht zuverlässig verhindert werden.

**Status:** Produktanforderungen dokumentiert; E2EE-Protokoll, Schlüsselverwaltung, Android-Hintergrundabfrage und rein dezentrale Umsetzung bleiben vor Implementierung technisch zu prüfen. Keine App-Implementierung, Builds oder GitHub Actions gestartet.


## Ergänzung vom 14.12.2026 – technische Machbarkeitsprüfung direkter Verbindungen

Die Recherche ist in [docs/TECHNISCHE_MACHBARKEIT_DIREKTVERBINDUNGEN.md](TECHNISCHE_MACHBARKEIT_DIREKTVERBINDUNGEN.md) dokumentiert.

**Zentrale Erkenntnis:** Unter der strikten Vorgabe ohne PEERfect- oder fremde Infrastruktur, Rendezvous, STUN, TURN und Relay kann PEERfect lokale Direktverbindungen (WLAN-NSD/mDNS, Bluetooth) sowie bestimmte direkte Internetverbindungen bei bekanntem und erreichbarem Endpunkt unterstützen. Eine allgemeine automatische Onlineabfrage aller Internetkontakte ist damit jedoch nicht zuverlässig möglich: IP-/Portdaten können veralten, NAT/CGNAT und Firewalls blockieren eingehende Verbindungen, und ein statischer QR-/Einladungslink aktualisiert Netzwerkdaten nicht nach einem Netzwechsel.

**Android-Grenze:** WorkManager PeriodicWorkRequest hat mindestens 15 Minuten Intervall und ist nicht sekundengenau. 10-/30-Sekunden-Abfragen können daher nicht als garantierte Hintergrundfunktion zugesagt werden. Aktive Prüfungen im Vordergrund oder über einen zulässigen sichtbaren Foreground Service sind separat zu prüfen und haben Akku-/Systemgrenzen.

**Statusmodell:** Online oder Beschäftigt nur bei frischem authentisiertem Nachweis; fehlgeschlagene Direktversuche und Timeouts ergeben ausschließlich „Unbekannt“. Einen Offline-Status gibt es nicht. Pending bleibt eine verschlüsselte lokale Ausgangswarteschlange und wird nur bei erfolgreicher direkter Verbindung übertragen.

**Wichtiger Zielkonflikt:** Vollständige Infrastrukturunabhängigkeit und automatische regelmäßige Onlineanzeige/zuverlässige Zustellung über beliebige Internetnetze sind mit den bisher bestätigten Mitteln nicht gleichzeitig allgemein erreichbar. Die Recherche ändert die Nutzerentscheidung nicht; keine Infrastruktur wird ohne ausdrückliche Freigabe ergänzt.

**Status:** Dokumentationsbasierte Vorprüfung abgeschlossen; kein Praxistest und keine Implementierung. Vor Architekturfreigabe muss der Zielkonflikt bewusst entschieden werden. Keine Builds oder GitHub Actions gestartet.


## Ergänzung vom 14.12.2026 – Praxistestplan und PEERfect-Ping

Der geplante Praxistest mit zwei Android-Geräten ist in [docs/PRAXISTESTPLAN_DIREKTVERBINDUNGEN_UND_PING.md](PRAXISTESTPLAN_DIREKTVERBINDUNGEN_UND_PING.md) dokumentiert.

**Neue Produktfestlegung zum Ping:**
- Eine PEERfect-Ping-Anfrage ist eine authentisierte App-zu-App-Anfrage an einen bestätigten Kontakt.
- Wenn das Zielgerät die Anfrage empfängt und antworten kann, meldet es seinen aktuell freigegebenen Status zurück: Online, Beschäftigt oder Unbekannt. Bei aktivem „Als Offline anzeigen“ antwortet es ausschließlich mit Unbekannt.
- „Beschäftigt“ verhindert die Ping-Antwort nicht; es ist eine Statusinformation, keine Verbindungssperre.
- Eine ausbleibende Antwort ergibt „Unbekannt“, niemals automatisch „Offline“.
- Antworten sollen an Anfragekennung/Nonce und Geräteidentität gebunden sowie kryptografisch authentisiert und zeitlich frisch sein. Alte Antworten dürfen nicht als aktueller Status gelten.
- Ping-Frequenz und Wiederholungen müssen Akku, Datenvolumen und Privatsphäre berücksichtigen.

**Praxistestmatrix:** Gleiches WLAN, isoliertes Gast-WLAN, unterschiedliche WLANs, WLAN/Mobilfunk, Mobilfunk/Mobilfunk, IPv4, IPv6, Dual Stack, Netzwechsel, Vordergrund, Hintergrund, Energiesparen, ausgeschaltetes/force-gestopptes Gerät und Bluetooth-Nähe.

**Status:** Testplan dokumentiert; noch nicht auf Geräten ausgeführt. Keine App-Implementierung, Builds oder GitHub Actions gestartet. Die strikte Infrastrukturvorgabe bleibt unverändert.


## Verbindliche Statuskorrektur vom 14.12.2026 – kein Offline-Status

Die neueste Nutzerentscheidung ersetzt sämtliche älteren Statusformulierungen in diesem Handoff und in früheren Konzeptabschnitten:

- PEERfect kennt und zeigt **keinen Status „Offline“**.
- Die einzigen angezeigten Präsenzzustände sind **Online**, **Beschäftigt** und **Unbekannt**.
- **Online** wird nur nach einer frischen, authentisierten direkten Ping-Antwort angezeigt.
- **Beschäftigt** wird nur angezeigt, wenn das Gerät auf den Ping authentisiert mit „Beschäftigt“ antwortet. Beschäftigt verhindert die Ping-Antwort nicht.
- **Unbekannt** gilt, wenn keine frische, verlässliche Antwort vorliegt oder der Nutzer seinen Präsenzstatus verbergen möchte. Ein Timeout, eine veraltete Adresse, NAT/CGNAT, Firewall, Netzwechsel, Energiesparen, App-Beendigung oder ausgeschaltetes Gerät führen ausschließlich zu Unbekannt.
- Die bisherige Option **„Als Offline anzeigen“** bleibt als Privatsphäre-Einstellung sinngemäß erhalten, zeigt anderen aber ausschließlich **Unbekannt**. Sie darf weder den tatsächlichen Status noch Zuletzt-online- oder indirekte Aktivitätshinweise offenlegen.
- Es gibt keine automatische oder manuelle Offline-Anzeige. PEERfect behauptet nicht, ein Gerät sei offline, nur weil es nicht antwortet.

Diese Regel ist für UI, Datenmodell, Ping-Protokoll, Diagnoseassistent, Chat-/Kontaktlisten und alle künftigen Dokumente verbindlich. Ältere Erwähnungen von „Offline“ sind überholt und dürfen nicht als Produktanforderung umgesetzt werden.


## Ergänzung vom 14.12.2026 – technische Architektur des PEERfect-Pings

Der Architekturentwurf ist in [docs/TECHNISCHE_ARCHITEKTUR_PEERFECT_PING.md](TECHNISCHE_ARCHITEKTUR_PEERFECT_PING.md) dokumentiert.

**Planungsstand:**
- Schichtenmodell aus Kontakt-/Geräteidentität, direkter Discovery, verschlüsseltem und gegenseitig authentisiertem Transport sowie Ping-Nachrichtenlogik.
- Lokale Discovery über NSD/DNS-SD/mDNS; Bluetooth als Nähe-Alternative; Internetverbindungen nur bei bekanntem, aktuellem und direkt erreichbarem Endpunkt. Kein universeller Discovery-Dienst.
- TLS 1.3 mit gegenseitiger Geräteauthentisierung und Bindung an bestätigte PEERfect-Geräteschlüssel ist ein Prüf-Kandidat, noch keine Bibliotheks-/Protokollfreigabe.
- Ping-Anfragen benötigen Anfragekennung/Nonce, Zielgerätekennung und Gültigkeitsgrenze. Antworten müssen an die bestätigte Geräteidentität gebunden, frisch und gegen Replay geschützt sein.
- Erlaubte Statuswerte ausschließlich Online, Beschäftigt und Unbekannt. „Als Offline anzeigen“ antwortet mit Unbekannt; keine Antwort, Timeout, veralteter Endpunkt oder ungültige Antwort bleiben ebenfalls Unbekannt.
- Android 16 und kommende lokale Netzwerkberechtigungen müssen beim lokalen Discovery-Design berücksichtigt werden.

**Offen:** Bibliothekswahl, Transportauthentisierung, Endpunktaktualisierung ohne Infrastruktur, Android-Hintergrundbetrieb und Intervall-/Backoff-Regeln. Der Entwurf ist keine Implementierung und keine Garantie globaler Erreichbarkeit.

**Status:** Architekturentwurf angelegt. Keine App-Implementierung, Builds oder GitHub Actions gestartet.


## Ergänzung vom 14.12.2026 – Vergleich Android-P2P-Bibliotheken und Transportwege

Der Vergleich ist in [docs/VERGLEICH_ANDROID_P2P_BIBLIOTHEKEN_UND_TRANSPORT.md](VERGLEICH_ANDROID_P2P_BIBLIOTHEKEN_UND_TRANSPORT.md) dokumentiert.

**Empfohlene Richtung:** Keine einzelne Drittanbieter-P2P-Bibliothek als Kern. Systemnahe, modulare Android-Bausteine:
- NSD/DNS-SD/mDNS für Geräte im selben WLAN.
- Wi-Fi Direct für direkte lokale Verbindungen ohne vorhandenen Router.
- Bluetooth RFCOMM als optionaler Nähe-Kanal.
- Direkte Socket-Verbindungen mit zu prüfendem TLS-/Geräteidentitätskonzept als gemeinsamer Transport, sobald eine direkte Route existiert.

Google Nearby Connections wird wegen Google-Play-Dienste-SDK und dokumentierter Erhebung von Nutzungs-/Gerätemetriken nicht als Kernabhängigkeit empfohlen. libp2p-Hole-Punching und WebRTC/ICE werden nicht als Kernlösung freigegeben, solange Koordinations-/Discovery- und Infrastrukturabhängigkeiten nicht mit der strikten Vorgabe vereinbar sind.

**Android-Versionen:** Android 17 (API 37) führt laut aktueller Dokumentation ACCESS_LOCAL_NETWORK für Apps mit Target SDK 37+ ein; NSD bietet einen systemeigenen Geräteauswahldialog als datenschutzfreundliche Alternative für gezielte Auswahl. Ziel-SDK und Berechtigungsstrategie bleiben zu prüfen.

**Wichtig – Vorrang der neuesten Nutzerentscheidung:** Ältere Handoff-Passagen zu WebRTC, STUN, Signalisierungsserver oder Relay-Fallback sind überholt. Für PEERfect gilt ausschließlich die später bestätigte strikte Direktarchitektur: kein STUN, TURN, Relay, Rendezvous, zentraler Signalisierungsdienst, DHT-/Bootstrap-Dienst oder Cloud-Fallback.

**Status:** Dokumentenvergleich und Empfehlung abgeschlossen; keine Bibliothek endgültig freigegeben und keine App-Implementierung begonnen. Keine Builds oder GitHub Actions gestartet.


## Ergänzung vom 14.12.2026 – Architektur zentraler Verbindungsmanager

Der Entwurf ist in [docs/ARCHITEKTUR_ZENTRALER_VERBINDUNGSMANAGER.md](ARCHITEKTUR_ZENTRALER_VERBINDUNGSMANAGER.md) dokumentiert.

**Konzept:** Ein gemeinsamer PeerConnectionManager bündelt Peer-Identität, DiscoveryCoordinator, CandidateRegistry, RouteSelector, direkte Transportadapter, SecureSession, ConnectionSession, Feature-Kanäle und Diagnose. Ping, Einzelchat, Anrufe und Dateiübertragung verwenden dasselbe Session-Interface statt eigener Netzwerkimplementierungen.

**Erlaubte direkte Adapter:** NSD/LAN, Wi-Fi Direct, optional Bluetooth RFCOMM sowie ein bereits authentisiert bekannter und direkt erreichbarer Internet-Endpunkt. Ein Kandidat ist zunächst nicht vertrauenswürdig; PEERfect-Geräteauthentisierung ist vor Feature-Zugriff zwingend.

**Verbindungszustände:** IDLE, DISCOVERING, CANDIDATES_FOUND, CONNECTING, AUTHENTICATING, SECURE, ACTIVE, DEGRADED, WAITING, REJECTED und CLOSED. Timeout oder fehlender direkter Pfad bedeutet Unbekannt, nie Offline.

**Transportwechsel:** Ein zweiter direkter Kanal darf erst nach erneuter vollständiger Authentisierung übernehmen. Nachrichten werden dedupliziert; Dateiübertragungen setzen nur verifizierte fehlende Chunks fort. Für Anrufe ist ein Wechsel nur bei sicher unterstütztem Medienprotokoll zulässig. Keine Relay-/Cloud-Ausweichroute.

**Android-Lifecycle:** NetworkCallback meldet Netzwerkänderungen, ist aber kein Erreichbarkeitsnachweis für Kontakte. NSD-Serviceinformationen müssen aktuell gehalten werden; Android 17 / Target SDK 37+ erfordert die lokale Netzwerkberechtigungsstrategie oder geeignete systemvermittelte NSD-Auswahl. Hintergrundprüfungen bleiben Best-Effort.

**Status:** Architekturentwurf erstellt; keine Bibliothek endgültig freigegeben, kein Code geändert, keine Builds oder GitHub Actions gestartet. Vor Implementierung sind TLS-/Schlüsselbindung, Berechtigungsstrategie, Transportwechsel und reale Gerätetests festzulegen.



## Ergänzung vom 14.12.2026 – SecureSession-Sicherheitsarchitektur

**Neues Dokument:** [docs/ARCHITEKTUR_SECURESESSION_UND_GERAETEIDENTITAET.md](ARCHITEKTUR_SECURESESSION_UND_GERAETEIDENTITAET.md)

**Geprüfter Ausgangsstand:** `development` stand zunächst auf `d993f91e0d93f10410bb56ad5eeebd8dd9db14c1`; dieser Stand stimmte mit der vorherigen Übergabe überein. Seit diesem Ausgangsstand wurden die SecureSession-Dokumentation und dieses Handoff ergänzt.

### Verbindliche Klarstellung zu älteren Dokumentstellen

Die aktuelle Produktvorgabe ist in den betroffenen Konzeptdokumenten bereinigt: **PEERfect verwendet keinerlei zentrale oder fremde Vermittlungsinfrastruktur.** Ausgeschlossen sind zentraler Server, Kontakt-/Namensverzeichnis, Signalisierung, STUN, TURN, Relay, Cloud-Fallback, Rendezvous, DHT und Bootstrap-Dienste.

### Technische Richtung und verbindliche Entscheidung

- SecureSession ist zwingende Sicherheitsgrenze für Ping, Chat, Gruppen, Anrufe und Dateiübertragung.
- Jedes Gerät erhält eine eigene Geräte-ID und ein eigenes Schlüsselpaar.
- Android Keystore mit EC P-256 / ECDSA SHA-256 ist der bevorzugte Kandidat für den langlebigen Geräteidentitätsnachweis; Hardware-Backed/StrongBox wird genutzt, wenn verfügbar.
- TLS 1.3 mit gegenseitiger Geräteauthentisierung (mTLS) über öffentliche Android-JSSE-/Conscrypt-Plattform-APIs ist der bevorzugte Transport-Sicherheitskandidat.
- TLS-Identität wird an den zuvor bestätigten PEERfect-Geräteschlüssel bzw. dessen SPKI-Fingerprint gebunden. Keine beliebigen Zertifikate, kein Trust-all.
- **Verbindliche Mindestversion: Android 10 (API 29).** TLS 1.3 ist die Mindestanforderung der SecureSession; kein stiller Downgrade auf TLS 1.2 und kein unsicherer Ersatzpfad. Android-Versionen unter API 29 werden nicht unterstützt.
- TLS 1.3 0-RTT wird für PEERfect ausgeschlossen; Anwendungsdaten erst nach vollständigem Handshake.
- **Verbindliches Mehrgeräte-Vertrauensmodell:** Jedes neue Gerät ist eine eigenständige Identität und muss von jedem bestehenden Kontakt einzeln und ausdrücklich freigegeben werden. Keine automatische Vertrauensübertragung durch das bisherige Gerät, andere Kontakte, Profilzugehörigkeit oder Anzeigenamen; keine Profil-Root-Key-Delegation. Bis zur individuellen Freigabe erhält das neue Gerät keinen Zugriff auf die Daten des jeweiligen Kontakts.
- Wiederverbindung und Transportwechsel erzeugen eine neue vollständig authentisierte Session.
- Nachrichten-IDs, Session-IDs, Nonces, Sequenzzähler, Deduplizierung und bestätigte Datei-Chunks schützen vor Replay und doppelter Verarbeitung.
- Lokale Sperre und signierte Widerrufsverteilung sind vorgesehen. Ohne zentrale Infrastruktur gibt es keine sofortige globale Widerrufszustellung an offline befindliche Kontakte; diese Grenze ist ausdrücklich dokumentiert.

### Offene Entscheidungen vor Implementierung

1. **Erledigt:** Mindest-Android-Version Android 10 (API 29); TLS 1.3 verbindlich.
2. **Erledigt:** Jedes neue Gerät muss von jedem bestehenden Kontakt einzeln freigegeben werden; keine automatische Delegation.
3. Keystore-/JSSE-Machbarkeit für gegenseitiges TLS mit exakt gepinnten Geräte-Zertifikaten.
4. Zertifikatsprofil und sichere TrustManager-Prüfung.
5. Schlüsselwechselintervall, Ablauf und Widerrufssynchronisierung.
6. Recovery bei Verlust aller Geräte.

**Erledigt in dieser Dokumentationsrunde:** Mindestversion Android 10 (API 29) sowie Einzelbestätigung jedes neuen Geräts durch jeden bestehenden Kontakt nach Nutzerfreigabe verbindlich festgelegt und in SecureSession-Architektur sowie Handoff dokumentiert; Branch und Handoff geprüft; Ping- und Verbindungsmanager-Dokumente gelesen; aktueller Branch mit Übergabe-Head verglichen (keine neuen Commits vor Arbeitsbeginn); offizielle Android-/TLS-/NIST-Dokumentation recherchiert; SecureSession-Architektur auf `development` angelegt; dieses Handoff ergänzt.

**Nicht durchgeführt:** Keine App-Implementierung, kein Prototyp, keine Builds, keine Tests und keine GitHub Actions gestartet. `main` blieb unangetastet.



## Ergänzung vom 14.12.2026 – Android Keystore / TLS-1.3-Machbarkeitsrecherche

Die technische Recherche wurde in [docs/ARCHITEKTUR_SECURESESSION_UND_GERAETEIDENTITAET.md](ARCHITEKTUR_SECURESESSION_UND_GERAETEIDENTITAET.md), Abschnitt 16, festgehalten.

**Ergebnis der Quellcode- und Dokumentationsprüfung:**
- Android erzeugt für asymmetrische Keystore-Schlüssel einen X.509-Zertifikatseintrag. Eine gültige Selbstsignatur setzt passende Signierberechtigungen, geeignete Digest-Freigabe, gültigen Schlüsselzeitraum und keine erforderliche interaktive Nutzer-Authentisierung voraus.
- Conscrypt verwendet den öffentlichen JSSE-Vertrag `X509KeyManager`: Es bezieht Zertifikatskette und `PrivateKey`-Objekt und bindet den Schlüssel über `OpenSSLKey.fromPrivateKeyForTLSStackOnly` ein.
- Für nicht exportierbare EC-Schlüssel sieht Conscrypt einen JCA-Wrapper vor, der Signaturoperationen an den Provider delegiert, der den übergebenen Schlüssel verwenden kann. Damit ist der Keystore-Schlüsselverweis als TLS-Schlüsselquelle technisch plausibel; der private Schlüssel muss nicht exportiert werden.
- Die Recherche beweist noch keine fehlerfreie Interoperabilität auf jedem Android-10/API-29-Gerät oder jeder OEM-Implementierung.

**Festgelegte Prüfstrategie:**
1. Zuerst Standard-`KeyManagerFactory` mit Android-Keystore-Eintrag prüfen.
2. Falls der Standardpfad nicht genügt, kontrollierten eigenen `X509ExtendedKeyManager` prüfen, der ausschließlich den nicht exportierbaren Keystore-Schlüsselverweis und die dazugehörige öffentliche Zertifikatskette liefert.
3. Beide TLS-Rollen, mTLS, TLS 1.3, Fingerprint-Pinning und geschlossene Negativtests prüfen.
4. Zertifikatsprofil und TrustManager-Regeln (Gültigkeit, Signatur, Key Usage, SPKI-Fingerprint, Geräte-ID und Schlüsselversion) vor Implementierungsfreigabe abschließen.

**Nächster Schritt:** Einen isolierten Machbarkeitstest für API 29 und neuere Android-Versionen planen. Erst nach dokumentiertem Erfolg und Review darf eine Implementierung freigegeben werden.

**Nicht durchgeführt:** Kein Geräte-/Emulatortest, kein Prototyp, keine App-Implementierung, keine Builds und keine GitHub Actions. `main` blieb unangetastet. Alle Arbeiten erfolgten ausschließlich auf `development`.



## Ergänzung vom 14.12.2026 – Zertifikatsprofil und TrustManager konkretisiert

Die detaillierte Spezifikation steht in [docs/ARCHITEKTUR_SECURESESSION_UND_GERAETEIDENTITAET.md](ARCHITEKTUR_SECURESESSION_UND_GERAETEIDENTITAET.md), Abschnitt 17.

**Vorgeschlagenes Geräte-Zertifikatsprofil:**
- X.509 v3, selbstsigniertes End-Entity-Zertifikat, kein CA-Zertifikat.
- EC P-256 / secp256r1, ECDSA mit SHA-256.
- Zufällige positive 128-Bit-Seriennummer; nicht der Android-Standardwert 1.
- Neutraler Subject/Issuer ohne persönliche Daten; keine IP-/DNS-Identität.
- Kritische Basic Constraints mit CA=FALSE.
- Kritische Key Usage ausschließlich digitalSignature.
- EKU mit genau clientAuth und serverAuth, da das Gerätezertifikat in beiden mTLS-Rollen verwendet wird.
- SKI/AKI auf denselben Geräteschlüssel bezogen.
- Vorgeschlagene Zertifikatsgültigkeit höchstens zwei Jahre; dies legt die Schlüsselrotationsfrist noch nicht fest.

**TrustManager-Vorschlag:**
- Für jede Verbindung an den lokal erwarteten und bereits freigegebenen Kontakt-/Geräte-SPKI-Pin gebunden.
- Beide Rollen prüfen Zertifikatskette, Gültigkeit, Selbstsignatur, Kurve/Signaturalgorithmus, Basic Constraints, Key Usage, EKU und unbekannte kritische Erweiterungen.
- Exakter SPKI-Fingerprint-Abgleich gegen den lokalen Pin; Geräte-ID, Schlüsselversion und Kontaktfreigabe zusätzlich im PEERfect-Handshake.
- Server verlangt Clientauthentisierung zwingend. Keine CA-weite Freigabe, kein Trust-all, keine Hostname-/IP-Adresse als Identitätsbeweis und keine Fallbacks.

**Wichtige zusätzliche Prüfung:** Android erlaubt laut Dokumentation den Austausch des Zertifikats eines bestehenden Keystore-Schlüsselpaars. Der API-29- und OEM-Test muss nachweisen, dass dies mit dem nicht exportierbaren PrivateKey-Verweis funktioniert und der Schlüssel unverändert im Keystore bleibt. Falls nicht, wird ein sicherer Alternativweg geprüft; Exportieren ist ausgeschlossen.

**Status:** Profil und TrustManager als konkreter Vorschlag dokumentiert; Zertifikatsgültigkeit von zwei Jahren ist noch nicht als Produktentscheidung bestätigt. Noch keine Implementierung, kein Prototyp, kein Geräte-/Emulatortest, keine Builds und keine GitHub Actions. `main` blieb unangetastet.

**Nächster Schritt:** Zertifikatsketten-Ersetzung und TLS-mTLS-KeyManager/TrustManager auf API 29 praktisch nachweisen; danach Schlüsselrotation und Recovery entscheiden.


## Ergänzung vom 14.12.2026 – Schlüsselrotation und Recovery voruntersucht

Die Recherche und der Architekturvorschlag stehen in [docs/ARCHITEKTUR_SECURESESSION_UND_GERAETEIDENTITAET.md](ARCHITEKTUR_SECURESESSION_UND_GERAETEIDENTITAET.md), Abschnitt 18.

**Wichtige Trennung:**
- Zertifikatserneuerung mit unverändertem SPKI-Fingerprint ist keine Schlüsselrotation.
- Reguläre Rotation bei noch verfügbarem Altschlüssel ist ein kontrollierter Übergang innerhalb derselben Geräteidentität.
- Geräteverlust, Keystore-Verlust oder Kompromittierung erzeugen eine neue Geräteidentität; keine alte Schlüsselkontinuität vortäuschen.

**Vorgeschlagene reguläre Rotation:**
- Neues Schlüsselpaar direkt im Android Keystore, privater Schlüssel nicht exportierbar.
- Geräte-ID bleibt für dieselbe Installation erhalten; Schlüsselversion steigt monoton.
- Rotationsnachricht bindet alte/neue Schlüsselversion und Fingerprints, Geräte-ID und eindeutige Rotations-ID.
- Alter Schlüssel signiert den Übergang, neuer Schlüssel beweist Besitz des neuen privaten Schlüssels.
- Kontakte prüfen den Übergang gegen ihren bereits bestätigten alten Schlüssel.
- Ob jeder Kontakt jede reguläre Rotation ausdrücklich bestätigen muss oder ein enger Kontinuitätsablauf genügt, ist noch offen. Bei Kompromittierungsverdacht reicht eine Signatur des alten Schlüssels ausdrücklich nicht.

**Verbindliche Konsequenz bei Geräteverlust/Restore:**
- Neues Gerät erhält neue Geräte-ID und neues Schlüsselpaar.
- Jeder bestehende Kontakt muss das Ersatzgerät einzeln freigeben; keine automatische Übernahme durch App-Backup, Profil oder anderes Gerät.
- Nach Wiederherstellung von App-Daten muss der Keystore-Alias geladen und der tatsächliche Besitz des passenden privaten Schlüssels per Signatur-Probe geprüft werden. Fehlt der Schlüssel oder passt er nicht, wird die Installation als neues Gerät behandelt und SecureSession bleibt bis zur Kontaktfreigabe gesperrt.
- Android Auto Backup kann große Teile der App-Daten sichern; Cloud-Backup und direkte Geräteübertragung haben getrennte Regeln. Die PEERfect-Backup-Policy ist noch offen und muss OEM-/API-übergreifend getestet werden.
- Ein optionales verschlüsseltes Nutzer-Datenarchiv wäre eine separate spätere Produktentscheidung und darf weder Geräteschlüssel noch globale Vertrauenswurzel enthalten.

**Offene Produktentscheidungen:**
1. Rotationsintervall bzw. Auslöser.
2. Explizite Kontaktbestätigung jeder regulären Rotation oder begrenzter Kontinuitätsablauf.
3. Umfang einer optionalen Nutzer-Datensicherung.
4. Aufbewahrung alter öffentlicher Schlüssel/Rotationsnachweise.
5. Nutzerhinweis auf lokale Daten, die vor Gerätewechsel noch nicht synchronisiert wurden.

**Status:** Recherche und Vorschlag dokumentiert; keine dieser offenen Produktentscheidungen als verbindlich festgelegt. Keine Implementierung, kein Prototyp, keine Builds, keine Tests und keine GitHub Actions. main blieb unangetastet.


## Ergänzung vom 14.12.2026 – Profil-Recovery und Smartphone-Wechsel entschieden

**Neue verbindliche Produktentscheidung:** Variante A eines separaten Profil-Recovery-Schlüssels ist angenommen.

- Bei der Ersteinrichtung wird zusätzlich zur Geräteidentität eine zufällige, offline aufzubewahrende Profil-Recovery-Autorität erzeugt.
- Der Recovery-Schlüssel bleibt getrennt vom Geräteschlüssel, TLS, TSL1 und APK-Signierung; er wird nicht an Server/Cloud übertragen und nicht in Android Auto Backup aufgenommen.
- Beim Smartphone-Wechsel erzeugt das neue Gerät eine neue Geräte-ID und einen eigenen nicht exportierbaren Android-Keystore-Schlüssel. Der alte private Geräteschlüssel wird niemals kopiert.
- Der Recovery-Schlüssel beweist kryptografisch die Kontinuität der bisherigen Profilidentität.
- **Jeder bestehende Kontakt muss das neue Gerät weiterhin einzeln und ausdrücklich annehmen.** Der Recovery-Nachweis ersetzt keine Kontaktfreigabe und gewährt vor Annahme keinen Zugriff auf Chats, Gruppen, Anrufe oder Dateien.
- Vorgesehene Kontaktmeldung: „[Anzeigename] hat sein Smartphone gewechselt und möchte wieder mit dir verbunden werden.“
- Aktionen: **„Benutzer wieder annehmen“** oder **„Ablehnen“**. Ergänzend darf „Profil-Recovery erfolgreich verifiziert“ angezeigt werden.
- Ohne Recovery-Schlüssel und ohne vertrauenswürdiges Altgerät ist die alte Profilidentität nicht sicher wiederherstellbar; dann ist eine neue Identität mit erneuter Kontaktbestätigung erforderlich.
- Der Recovery-Schlüssel stellt keine lokalen Nachrichten oder Dateien wieder her. Datenmigration bleibt getrennt.
- Die strikte Direktarchitektur ohne zentrale Dienste oder Fallbacks bleibt unverändert.

**Offen:** Recovery-Format/Kodierung, sichere Anzeige und Eingabe, Rotation/Widerruf des Recovery-Vertrauensankers, Replay-/Parallel-Anfragebehandlung und separates Datenbackup.

**Arbeitsstand:** development wurde vor der Änderung mit dem zuletzt bekannten Head 912bfdfada6c6b9974d86509647acfa23faccef3 verglichen: identisch, keine fremden neuen Commits. Beide Dokumente wurden frisch aus development abgerufen und ihre Blob-SHAs vor der Änderung geprüft. Nur Architekturentwurf und Handoff werden ergänzt.

**Nicht durchgeführt:** Keine App-Implementierung, kein Prototyp, keine Builds, keine Tests und keine GitHub Actions. main blieb unangetastet.


## Ergänzung vom 14.12.2026 – Recovery-Datei und lokale Smartphone-Ablage entschieden

**Verbindliche kryptografische Architekturvorgabe für Recovery-Datei Version 1:**
- Standarddatei: `PEERfect_Recovery.pfr`; die Endung ist PEERfect-spezifisch.
- CMS `AuthEnvelopedData` (RFC 5083) mit AES-256-GCM (RFC 5084), 12-Byte-Nonce und 16-Byte-Tag.
- CMS `PasswordRecipientInfo` (RFC 3211), PBKDF2-HMAC-SHA-256 mit 600.000 Iterationen, 16-Byte-Salt und 32-Byte abgeleitetem KEK; der pro Export frische 32-Byte Content-Encryption-Key wird mit RFC 3211 PWRI-KEK und AES-256-CBC als innerem Wrap-Algorithmus (korrigiert am 26.12.) geschützt.
- Verschlüsselter Inhalt: DER-Payload mit PKCS#8-`PrivateKeyInfo` des separaten EC-P-256-Profil-Recovery-Schlüssels und minimalen Profilmetadaten (präzisiert am 26.12.).
- Kennwort mindestens 16 Unicode-Zeichen; empfohlen Passwortmanager-generiert mit mindestens 20 Zeichen oder mindestens fünf zufällige Wörter. NFC-normalisieren und UTF-8-kodieren; nicht speichern oder gemeinsam mit der Datei ablegen.
- Keine schwächeren Profile, unbekannten Algorithmen oder stillen Downgrades. KDF-Parameter müssen zugleich gegen unbeschränkte Rechenlast begrenzt werden.
- Argon2id wird nicht in dieses CMS-Profil eingebaut; PBKDF2 ist hier bewusst die standardisierte KDF für CMS PasswordRecipientInfo und interoperables Passwort-Key-Wrapping.
- AES-GCM-Authentisierung muss vor Freigabe entschlüsselter Daten erfolgreich sein. Anschließend DER-/Schlüsseltyp prüfen, öffentlichen Schlüssel ableiten und exakt mit dem gespeicherten Recovery-Vertrauensanker vergleichen; frische Signaturprobe verlangen.
- Der Nutzer darf die Datei direkt lokal speichern und manuell auf USB/ein getrenntes Offline-Medium kopieren. PEERfect selbst lädt sie nicht in Cloud-Dienste und nimmt sie nicht ins automatische Android-App-Backup auf; Ausschluss-/Transferverhalten ist noch plattformübergreifend zu prüfen.
- Export erst nach erneutem Einlesen und vollständiger kryptografischer Verifikation als erfolgreich melden; danach ausdrücklich zweite Kopie empfehlen.
- Kontaktfreigabe bleibt weiterhin einzeln und ausdrücklich erforderlich. Die Recovery-Datei stellt keine lokalen Chats oder Dateien wieder her.

**Offen vor Implementierung:** konkrete gepflegte CMS-Bibliothek, API-29-/OEM-Interoperabilitätsnachweis, Backup-/Transfer-Ausschlüsse, Kennwort-UX, Recovery-Key-Rotation/Widerruf und praktische Negativtests. Die Architekturvorgabe ist festgelegt, aber noch nicht als Android-Kompatibilität getestet.

**Arbeitsregeln eingehalten:** Vor der Änderung wurde `development` mit dem zuletzt bekannten Stand `cd53f295d88799d4993a0b0179922d6e0450d9f0` verglichen (identisch, keine fremden Commits). Die beiden Dateien wurden frisch abgerufen; ihre aktuellen Blob-SHAs werden für die Updates verwendet. Nur SecureSession-Architektur und Handoff werden ergänzt.

**Nicht durchgeführt:** Keine App-Implementierung, kein Prototyp, keine Builds, keine Tests und keine GitHub Actions. `main` blieb unangetastet.


## Ergänzung vom 26.12.2026 – Recovery-Konzept konsolidiert

**Ausgangsstand verifiziert:** development `df2bf5541529c1b684c7c32c6e6ba11f4bfa1e72` entspricht der letzten dokumentierten Arbeit; main `129277b77aefc2e934ac7260249c3566d4ff1bd2`. Alle vorhandenen geänderten Dateien wurden mit aktuellem Blob-SHA und vollständiger Dateigröße geprüft.

- [x] Standardkonflikt RFC3394/RFC3211 im Passwortempfänger korrigiert; sonstiges AES-GCM/PBKDF2-Sicherheitsprofil bleibt erhalten.
- [x] [Recovery-Spezifikation](ARCHITEKTUR_RECOVERY_ROTATION_UND_BACKUP.md) ergänzt: minimale verschlüsselte Profil-ID/Version/SPKI/PKCS#8, konkrete Bibliothekskandidaten, reguläre Rotation vs. Kompromittierung, Konflikt-/Rollback-Schutz, getrennte Kontaktwiederannahme, Backup und lokale Speicher-/Kennwort-UX. Keine automatische Kontaktwiederherstellung ohne direkte Erreichbarkeit; keine zentrale Infrastruktur.
- [x] Ältere widersprüchliche Mehrgeräte-Passagen in Kontakt-/Identitätsdokumenten korrigiert.
- [ ] Review der konkretisierten Entwurfsparameter und anschließender isolierter Machbarkeitstest (TLS/Keystore/Pinning, danach CMS-Import/-Export auf API 29+). App-Umsetzung nicht freigegeben; keine Build-/Action-Ausführung und keine Geräteversuche.

Nächster sinnvoller Arbeitsschritt: den Pairing-/Einladungspfad und die isolierten Machbarkeitstestfälle als technische Abnahmespezifikation finalisieren. Erst nach Freigabe Implementierung des kleinsten Sicherheitskerns.


## Ergänzung vom 26.12.2026 – Pairing und Sicherheits-Gates

- [x] Auf Basis des verifizierten Recovery-Commits `9d31ea38f9239805db9e1865811191c0470da563` die [Pairing-Architektur mit Prüfplan](ARCHITEKTUR_PAIRING_UND_SICHERHEITSPRUEFPLAN.md) ausgearbeitet: drei Kontaktwege, beidseitiger Kandidaten-Pin-Abgleich, getrennte TLS-Pairing-Sitzung, zweckgebundene Einmal-Einladung, individuelle gegenseitige Annahme, Replay- und Abbruchregeln.
- [x] G0–G8 als nachvollziehbare Abnahmereihenfolge dokumentiert. Keine Infrastruktur oder automatische Vertrauensübertragung hinzugefügt.
- [ ] Provider-/API-29-Machbarkeitstest mit synthetischen Testschlüsseln als nächste echte Entwicklungsetappe nach Freigabe. Kein App-Code, Build, Test oder Action im jetzigen Dokumentationspaket.

Main bleibt unverändert. Die Produktvorgaben sind verbindlich, konkrete technische Prototyp-Parameter sind zu verifizieren. Benutzer hat am 26.12. ausdrücklich die technischen Detailentscheidungen delegiert; Architektur- und Sicherheitsgrenzen bleiben erhalten.
