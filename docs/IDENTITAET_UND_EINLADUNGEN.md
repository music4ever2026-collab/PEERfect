# PEERfect – Profil, Kontakte, Einladungen und Gerätevertrauen

**Stand:** 14.12.2026  
**Status:** Produktvorgaben und Architekturgrenzen; technische Umsetzung offen  
**Arbeitsbranch:** `development`  
**Android Application ID:** `de.vold3mort.peerfect`

## 1. Profil und Registrierung

- Bei der Registrierung ist ausschließlich ein innerhalb der App eindeutiger Anzeigename verpflichtend.
- Der Name darf Klarname oder frei gewählter Nickname sein.
- Profilfoto und weitere Angaben sind freiwillig.
- Keine Pflicht-Telefonnummer, E-Mail-Adresse, Anschrift, Geburtsdatum oder Klarnamenprüfung.
- Ein Anzeigename ist keine verifizierte bürgerliche Identität.
- Es gibt keine globale Namenssuche und kein öffentliches oder zentrales Nutzerverzeichnis.

## 2. Drei gleichberechtigte Kontaktwege

PEERfect bietet drei gleichberechtigte Wege zur Kontaktaufnahme:

1. **QR-Code:** Persönlichen Einladungscode vor Ort scannen. Der QR-Code enthält ein zweckgebundenes Einladungspaket und gegebenenfalls die dafür vorgesehenen Identitäts-/Verbindungsdaten.
2. **Persönlicher Einladungslink:** Link über einen selbst gewählten externen Kanal teilen, z. B. E-Mail oder einen anderen Messenger. Der externe Kanal dient ausschließlich zum Teilen des statischen Einladungspakets, niemals als PEERfect-Nachrichten-, Datei- oder Relay-Transport.
3. **Lokale Geräteerkennung:** PEERfect-Geräte in der Nähe über erlaubte lokale Android-Verfahren finden, z. B. NSD/mDNS im selben WLAN, Wi-Fi Direct oder optional Bluetooth RFCOMM.

Für alle drei Wege gelten dieselben Sicherheitsregeln:

- Ein gefundener Gerätename, eine IP-Adresse, ein QR-Code oder eine Bluetooth-Verbindung ist allein kein Identitätsnachweis.
- Beide Seiten prüfen die kryptografische PEERfect-Geräteidentität.
- Die empfangende Person muss die Kontaktanfrage ausdrücklich annehmen oder ablehnen.
- Linkbesitz oder QR-Scan erzeugt niemals automatisch eine Freundschaft.
- Ein Kontakt erhält dadurch keinen Zugriff auf private Chats, persönliche Dateien oder Gruppen, denen er nicht ausdrücklich beigetreten ist.
- Blockierte Kontakte können keine neuen Anfragen oder Einladungen zustellen.

Nach Annahme wird der Kontakt lokal als „Freund“ oder „Familie“ kategorisiert. Diese Kategorie ist eine persönliche Organisationsentscheidung und kann auf beiden Seiten unterschiedlich sein.

## 3. Einladungen und Gruppen

### Kontakteinladungen

- Einladungen können von jedem Mitglied erstellt und geteilt werden.
- Einladungen sind kryptografisch zufällig, zweckgebunden, zeitlich begrenzt und widerrufbar.
- Eine Kontakteinladung löst höchstens eine Kontaktanfrage aus.
- Tokenformat, Ablaufzeit, Einmal-/Mehrfachverwendung und Replay-Schutz werden vor Implementierung spezifiziert.
- Einladungen dürfen keine dauerhaften universellen Zugangsrechte enthalten.

### Gruppeneinladungen

- Jeder Nutzer darf Gruppen erstellen.
- Gruppen können als öffentlich oder privat gekennzeichnet sein. Diese Kennzeichnung erzeugt keine globale Suchbarkeit: Ohne zentrales Verzeichnis gibt es keine öffentliche globale Gruppensuche.
- Beitritt erfolgt über eine konkrete Einladung oder einen bewusst ausgelösten lokalen Beitrittsvorgang. Der Empfänger sieht die Gruppeninformationen und entscheidet bewusst.
- Gruppenbeitritt öffnet keine persönlichen Dateibereiche.
- Rollen, Rechte und automatische Inhabernachfolge sind im Projekt-Handoff dokumentiert.
- Gruppenadministratoren erhalten keine zusätzlichen Rechte an persönlichen Dateien.

## 4. Direkte Kommunikation – verbindliche Grenzen

PEERfect kommuniziert ausschließlich direkt zwischen den beteiligten Apps/Geräten.

Ausgeschlossen sind:
- zentraler PEERfect-Server;
- zentrale Konto-, Kontakt- oder Namensdatenbank;
- zentraler Signalisierungs- oder Rendezvous-Dienst;
- STUN, TURN, Relay und Hole Punching über Koordinationsdienste;
- DHT-/Bootstrap-Infrastruktur;
- Cloud-Fallback, zentrale Nachrichtenwarteschlange oder Cloud-Zwischenspeicher.

Ein externer Messenger oder E-Mail-Dienst darf vom Nutzer zum Teilen eines Einladungslinks verwendet werden. Er wird dadurch nicht Teil des PEERfect-Transports.

Ist keine direkte Verbindung möglich, bleibt die Anfrage bzw. Nachricht lokal ausstehend. Die App wartet auf eine neue direkte Verbindungsmöglichkeit und erklärt die Einschränkung. Eine Zustellung über einen fremden Dienst findet nicht statt.

## 5. Geräteidentität und Verlust

- Jedes Gerät erhält eine eigene zufällige Geräte-ID und eigene kryptografische Geräteschlüssel.
- Private Geräteschlüssel werden nicht ungeschützt exportiert oder zwischen Geräten kopiert.
- Geräteidentität wird an den zuvor bestätigten öffentlichen Schlüssel/Fingerprint gebunden.
- Ein neues Gerät erhält keinen Zugriff allein aufgrund desselben Anzeigenamens oder Profilbezugs.
- Ein verlorenes oder kompromittiertes Gerät muss lokal gesperrt und bei nächster direkter Verbindung als widerrufen bekannt gemacht werden.
- Ohne zentrale Infrastruktur kann ein Widerruf offline befindliche Kontakte nicht sofort erreichen. Diese Grenze ist ausdrücklich zu berücksichtigen.
- Bereits heruntergeladene oder entschlüsselte Inhalte können nicht zuverlässig fern gelöscht werden.

## 6. Neues Gerät und Wiederherstellung

Bevorzugter Ablauf, wenn ein vertrauenswürdiges Gerät noch verfügbar ist:

1. Neues Gerät erzeugt eine eigene Geräte-ID und eigene Schlüssel.
2. Neues Gerät zeigt eine kurzlebige QR-Kopplungs-Challenge.
3. Ein bereits vertrauenswürdiges Gerät scannt den Code und authentisiert den Kopplungsvorgang direkt.
4. Der Nutzer bestätigt das neue Gerät ausdrücklich.
5. Das Altgerät stellt den neuen öffentlichen Geräteschlüssel vor. Jeder bisherige Kontakt muss seine eigene Bindung an das neue Gerät ausdrücklich bestätigen.
6. Private Geräteschlüssel werden nicht kopiert.

Freiwilliges Wiederherstellungspaket:

- Wird lokal erzeugt und vom Nutzer selbst sicher aufbewahrt.
- Enthält nur die nach einem gesonderten Kryptografieentwurf erforderlichen verschlüsselten Wiederherstellungsdaten.
- Wird weder an PEERfect noch an einen Server übermittelt.
- Ohne vertrauenswürdiges Gerät und ohne gültiges vorbereitetes Wiederherstellungspaket ist eine sichere Wiederherstellung der alten Identität nicht möglich; dann muss eine neue Identität aufgebaut und Kontakte müssen erneut bestätigt werden.
- Keine Support-Hintertür und kein Reset allein über Anzeigenamen.

## 7. Offene technische Entscheidungen

1. Konkretes, direktes Einladungspaket für Link und QR einschließlich Ablauf, Widerruf und Replay-Schutz.
2. Direkter Austausch aktueller Verbindungsparameter ohne zentrale Signalisierung.
3. Exakte Bindung von Kontaktannahme und Geräte-Fingerprint an SecureSession.
4. Erledigt: Einzelbestätigung jedes neuen Geräts durch jeden Kontakt; keine Profil-Root-Key-Delegation.
5. Recovery-Format und Schlüsselrotation: [Entwurf vom 26.12.](ARCHITEKTUR_RECOVERY_ROTATION_UND_BACKUP.md); Review und Gerätetest offen.
6. Dezentrale Gruppenverteilung, Gruppenbeitritt und Schlüsselwechsel.
7. Praktische Android-Kompatibilität von NSD, Wi-Fi Direct und Bluetooth.

**Status:** Produktgrundlagen und drei Kontaktwege dokumentiert. Keine globale Nutzer-/Gruppensuche und keine zentrale Vermittlungsinfrastruktur. Kryptografische Details und Implementierung bleiben offen.

