# PEERfect – Projektübergabe

**Stand:** 13.12.2026  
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

Geplant:
- Einzelchats und Gruppenchats.
- Kontakte aus Familie und Freundeskreis; kein starrer Familienkreis.
- Nutzer können andere Nutzer gezielt über die Namenssuche finden und Freundschaftsanfragen senden. Es gibt kein frei durchsuchbares/browsbares Gesamtverzeichnis.
- Namen sind innerhalb von PEERfect eindeutig; ein bereits vergebener Name kann bei der Registrierung nicht erneut verwendet werden.
- Empfangende Nutzer können Anfragen annehmen oder ablehnen. Bei Annahme wird der Kontakt in der eigenen Kontaktliste als „Freund“ oder „Familie“ kategorisiert.
- Jeder Nutzer darf Gruppen erstellen. Der Ersteller legt die Gruppenrechte fest und entscheidet, welche Mitglieder welche Aktionen ausführen dürfen.
- Gruppen können ebenfalls gesucht und gefunden werden, wenn sie auf „Öffentlich“ stehen. Gruppen mit Einstellung „Privat“ erscheinen nicht in der Suche.
- Wer einer Gruppe hinzugefügt/eingeladen wird oder einer öffentlichen Gruppe beitritt, wird unmittelbar Mitglied; es ist keine zusätzliche Annahme erforderlich. Mitglieder können die Gruppe jederzeit selbstständig verlassen.
- Ende-zu-Ende-verschlüsselte Nachrichten.
- Interne technische Nutzer-/Gerätekennungen und kryptografische Gerätebindung, ohne dass Nutzer Schlüssel oder Identitätsdaten eingeben müssen.

**Bestätigter einfacher Einstieg:** Nach Installation ist nur ein eindeutiger Anzeigename Pflicht. Er darf Klarname oder Nickname sein. Ist der Name bereits vergeben, muss ein anderer gewählt werden. Profilfoto und alle weiteren Angaben sind freiwillig. Keine Pflicht-Telefonnummer, E-Mail-Adresse oder Klarnamenprüfung. Nutzer sollen gegenüber anderen pseudonym auftreten können.

**Namenssuche und Freundschaft:** Nutzer können gezielt nach Namen suchen und Freundschaftsanfragen senden. Es gibt kein frei browsbares Nutzerverzeichnis. Der Empfänger nimmt an oder lehnt ab. Bei Annahme ordnet der Empfänger den neuen Kontakt in seiner eigenen Liste der Kategorie „Freund“ oder „Familie“ zu. Diese Kategorie ist eine persönliche Organisationsentscheidung und keine global festgelegte Eigenschaft des Kontakts.

**Gruppensuche und Sichtbarkeit:** Gruppen erhalten eine Sichtbarkeitseinstellung „Öffentlich“ oder „Privat“. Öffentliche Gruppen können über die Suche gefunden werden; private Gruppen werden nicht in Suchergebnissen angezeigt. Der Beitritt zu einer öffentlichen Gruppe erfolgt direkt; eine zusätzliche Annahme ist nicht vorgesehen. Welche Gruppeninformationen die Suche als Vorschau preisgibt, bleibt noch festzulegen.

**Einladungen:** Auch normale Mitglieder dürfen andere Personen einladen. Beispiel: Die Ehefrau kann eine Freundin einladen. Eine Einladung gewährt nur den vorgesehenen Kontakt-/Gruppenzugang und öffnet nicht automatisch private Chats oder Dateien. Die genaue Kontakt-/Gruppen-UX wird noch spezifiziert.

Die technische Identität bleibt intern und unsichtbar im Hintergrund; sie dient nur Gerätesicherheit und Berechtigungsprüfung. Vollständige Anonymität gegenüber Signalisierungsdienst/Netzinfrastruktur wird nicht versprochen; notwendige Metadaten sind zu minimieren und transparent zu dokumentieren.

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

### Technische Richtung – Empfehlung, noch nicht endgültig festgelegt

Als aussichtsreichste technische Basis wird **WebRTC mit RTCDataChannel** geprüft. WebRTC-DataChannels unterstützen beliebige binäre Daten; ICE hilft, direkte Verbindungswege zwischen Geräten zu finden. Die Signalisierung (z. B. HTTPS/WebSocket) tauscht nur Verbindungsangebote, Antworten und ICE-Kandidaten aus und überträgt keine Dateiinhalte.

Für die verbindliche PEERfect-Vorgabe wäre die Konfiguration strikt:
- STUN zur Ermittlung möglicher direkter Verbindungswege ist erlaubt.
- **Kein TURN-Server**, keine Relay-Kandidaten und kein Relay-Fallback.
- Wenn ICE keinen direkten Pfad aufbauen kann, wird der Transfer pausiert und später erneut versucht.
- Die Identität des Gegenübers muss zusätzlich kryptografisch an den Verbindungsaufbau gebunden werden. Die Signalisierung darf nicht allein als Vertrauensinstanz gelten.
- Dateiübertragung in eigenen, bestätigten Chunks mit Manifest, Integritätsprüfung und dauerhaft gespeichertem Resume-Status.

WebRTC verschlüsselt den DataChannel-Transport mit DTLS. Das ersetzt jedoch nicht die notwendige Prüfung, ob tatsächlich das erwartete Familiengerät verbunden ist. Identitätsbindung und Berechtigungsprüfung werden deshalb als eigene Architekturschicht geplant.

### Android-Hintergrundbetrieb – technische Einschränkung

Android garantiert nicht, dass eine App dauerhaft im Hintergrund erreichbar bleibt. Aktive, vom Nutzer gestartete Übertragungen sollen über die dafür passende Android-Datenübertragungs-API bzw. einen zulässigen Foreground Service mit sichtbarer Benachrichtigung laufen. Die konkrete Service-Art und Wiederaufnahme-Strategie werden anhand der tatsächlichen Android-Zielversion festgelegt. Android 15+ begrenzt bestimmte Foreground-Service-Laufzeiten; Android 16 führt zusätzliche Quoten für Hintergrundjobs ein. Ein dauerhafter, unsichtbarer 24/7-P2P-Server darf daher nicht versprochen werden.

Referenzen:
- WebRTC Peer Connections / Signalisierung / ICE / DataChannels: https://webrtc.org/getting-started/peer-connections
- Android Foreground-Service-Typen: https://developer.android.com/develop/background-work/services/fgs/service-types
- Android Änderungen an Foreground Services (Android 15/16): https://developer.android.com/develop/background-work/services/fgs/changes
- Android Optionen für Datentransfers im Hintergrund: https://developer.android.com/develop/background-work/background-tasks/data-transfer-options

## 6. Sicherheit, TSL1-Lizenzprüfung und Schlüssel

- Etablierte, geprüfte Kryptografie verwenden; keine eigene Kryptografie erfinden.
- Ende-zu-Ende-Verschlüsselung für Chats und Dateien.
- Geräte-/Identitätsbindung, sichere Schlüsselverwaltung und serverseitige Autorisierung.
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
- Letzter vor dieser Handoff-Aktualisierung geprüfter Stand von `development`: `81016cd0dc5621f0fa3348be1965a47c58d464c5`.
- Letzter vor dieser Handoff-Aktualisierung geprüfter Blob-SHA von `docs/HANDOFF.md`: `fd73fdc05bbd388c4b0b2bc21e68adb310b10bde`.
- Noch keine App-Dateien, keine Implementierung, keine Builds und keine Actions gestartet.

## 9. Nächste Schritte

1. Das einfache Gruppenrechte-UI finalisieren und den festgelegten Inhaberübergabeablauf technisch sowie in der Oberfläche abbilden; anschließend mit Chat- und Dateifreigaben abgleichen.
2. WebRTC/RTCDataChannel als bevorzugte Option gegen Android-Bibliotheksreife, reine Direktverbindung (STUN, TURN aus) und Gerätekompatibilität prüfen; noch keine endgültige Festlegung.
3. Android-Hintergrundbetrieb anhand der aktuellen Foreground-Service- und User-Initiated-Data-Transfer-Regeln konkret planen.
3. Rechte-/Freigabemodell für Ordner und Dateien präzisieren (Vererbung, individuelle Ausnahmen, Widerruf und Löschverhalten).
4. App-Grundgerüst und Projektstruktur planen und anschließend auf `development` anlegen, ohne automatisch Builds oder Actions auszulösen.
6. TSL1-Verifier mit dem oben bestätigten öffentlichen Schlüssel integrieren und gegen gültige, ungültige sowie manipulierte Tokens testen.
7. Update-/Release-Pipeline mit signierten APKs, Signaturprüfung und nachvollziehbaren Releases einrichten, ohne unbeabsichtigt Actions auszulösen.
8. Messenger und P2P-Dateitransfers schrittweise umsetzen und dokumentieren.

## 10. Arbeitsstand dieses Handoffs

**Erledigt:** Repository geprüft; `development` angelegt; PEERfect-Konzept und feste P2P-Entscheidung dokumentiert; einfacher Einstieg mit eindeutigem Pflichtnamen, freiwilligem Foto/Profil und pseudonymer Nutzung bestätigt; gezielte Namenssuche mit Freundschaftsanfragen und Annahme/Ablehnung bestätigt; Kontaktkategorie „Freund“/„Familie“ bei Annahme bestätigt; öffentliche/private Gruppensichtbarkeit und Gruppensuche bestätigt; jeder darf Gruppen erstellen, der Ersteller legt Rechte fest, Gruppenbeitritt nach Hinzufügen/Einladung bzw. öffentlicher Suche erfolgt direkt und Mitglieder können jederzeit selbst austreten; vier APK-Signierungs-Secrets in den Referenzprojekten verifiziert und vom Nutzer in PEERfect eingetragen; TSL1-Public-Key direkt aus Licence Studio erhalten, vom Nutzer bestätigt und Fingerprint unabhängig gegengeprüft; APK- und TSL1-Schlüssel klar voneinander abgegrenzt.

**Offen:** WebRTC-Implementierungs-/Bibliothekswahl und finale P2P-Verbindungsarchitektur; Kontakt-/Gruppenmodell und Einladungsablauf; minimale interne Geräteidentität und Wiederherstellung; konkrete UI-Ausgestaltung der Gruppenrechte und technische/UI-Umsetzung der festgelegten Inhaberübergabe; Android-Hintergrundbetrieb; App-Grundgerüst; TSL1-Verifier-Implementierung; Update-/Release-Pipeline. **Erledigt:** Paketname/Application ID `de.vold3mort.peerfect` festgelegt; einfacher Profilstart (Name Pflicht, Foto/weitere Angaben freiwillig), pseudonyme Nutzung und Einladungen auch durch normale Mitglieder als Produktvorgabe festgehalten. Noch keine App-Implementierung, Builds oder Actions gestartet.

**Wichtig:** Dieses Dokument nach jedem größeren Arbeitsschritt aktualisieren, damit ein neuer Chat nahtlos fortsetzen kann.


## Ergänzung vom 14.12.2026 – Gruppeninhaberschaft und Austritt (konzeptionell abgeschlossen)

Die Inhaberübergabe wird wie folgt verbindlich als Produktregel festgelegt:

1. Der Gruppeninhaber kann die Inhaberschaft jederzeit an ein bestehendes Gruppenmitglied übertragen. Eine Übertragung ist nicht auf bereits ernannte Administratoren beschränkt.
2. Die ausgewählte Person muss die Übernahme ausdrücklich bestätigen. Erst nach dieser Bestätigung wird die Inhaberschaft atomar übertragen. Bis dahin bleibt der bisherige Inhaber verantwortlich; eine Ablehnung oder ausbleibende Bestätigung verändert die Gruppe nicht.
3. Der bisherige Inhaber kann die Übergabe abbrechen oder ein anderes Mitglied auswählen. Bei einer Übertragung ohne Austritt wird er anschließend normales Mitglied; der neue Inhaber kann ihn bei Bedarf erneut zum Administrator ernennen.
4. Beim Austritt des Inhabers führt die App durch einen klaren Übergabeablauf: Nach bestätigter Übernahme verlässt der bisherige Inhaber die Gruppe. Die Gruppe, ihre Mitglieder, Nachrichten und Einstellungen bleiben bestehen.
5. Nimmt niemand die Inhaberschaft an, kann der bisherige Inhaber den Vorgang abbrechen und zunächst in der Gruppe bleiben oder – nach deutlicher Warnung und einer zusätzlichen Bestätigung – die Gruppe endgültig für alle löschen. Eine automatische Übertragung an ein zufällig ausgewähltes Mitglied findet nicht statt.
6. Ist der Inhaber das letzte Mitglied, kann er die Gruppe endgültig löschen. Eine verwaiste Gruppe ohne verantwortlichen Inhaber wird dadurch vermieden.
7. Gruppenlöschung ist eine eigene, irreversible Aktion und darf nicht mit „Gruppe verlassen“ verwechselt werden. Vor der endgültigen Löschung werden die Folgen klar angezeigt.
8. Jede erfolgreiche Inhaberübergabe wird den Gruppenmitgliedern transparent mitgeteilt.

Damit bleibt die Regel erhalten, dass jedes Mitglied die Gruppe verlassen kann. Beim Inhaber wird lediglich sichergestellt, dass die Gruppe vorher eine verantwortliche Person hat oder bewusst gelöscht wird. Die technische Umsetzung muss Übergabe und Austritt als zusammenhängenden, gegen Teilfehler abgesicherten Vorgang behandeln.

**Status:** Produktentscheidung abgeschlossen; technische Umsetzung und UI bleiben offen.
