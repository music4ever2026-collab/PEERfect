# PEERfect – Kontakte, Einladungen und Gerätewiederherstellung

**Stand:** 14.12.2026  
**Status:** Produktkonzept; kryptografische Details und Implementierung noch offen  
**Arbeitsbranch:** `development`  
**Android Application ID:** `de.vold3mort.peerfect`

## 1. Verbindliche Leitplanken

- Ein innerhalb von PEERfect eindeutiger Anzeigename ist die einzige Pflichtangabe bei der Registrierung.
- Profilbild und weitere Angaben sind freiwillig. Keine Pflicht-Telefonnummer, E-Mail-Adresse, Anschrift oder Klarnamenprüfung.
- Es gibt keine globale Namenssuche und kein zentrales oder frei browsbares Nutzerverzeichnis.
- Jedes Gerät besitzt eine eigene Geräte-ID und eigene kryptografische Schlüssel.
- Eine Einladung gewährt niemals stillschweigend Zugriff auf private Chats, persönliche Dateien oder andere Gruppen.
- Ende-zu-Ende-Verschlüsselung und gegenseitige Geräteauthentisierung bleiben verbindlich.

## 2. Drei gleichberechtigte Kontaktwege

1. **QR-Code:** Persönlichen Kontakteinladungs-QR-Code vor Ort scannen.
2. **Einladungslink:** Persönlichen Kontakteinladungslink über einen selbst gewählten externen Kanal teilen, z. B. E-Mail oder einen anderen Messenger. Der externe Kanal transportiert nur das vom Nutzer geteilte Einladungspaket und ist kein PEERfect-Transport.
3. **Lokale Geräteerkennung:** PEERfect-Geräte in der Nähe über erlaubte direkte Android-Verfahren finden, z. B. NSD/mDNS im selben WLAN, Wi-Fi Direct oder optional Bluetooth RFCOMM.

Alle drei Wege sind gleichberechtigt und verwenden dieselbe kryptografische Identitätsprüfung. Ein Gerätename, eine IP-Adresse, ein QR-Scan oder eine Bluetooth-Verbindung allein begründet kein Vertrauen.

Die empfangende Person muss die Kontaktanfrage ausdrücklich annehmen oder ablehnen. Linkbesitz oder bloßes Auffinden erzeugt keine Freundschaft. Nach Annahme wird der Kontakt lokal als „Freund“ oder „Familie“ kategorisiert.

## 3. Persönliche Kontakteinladung

- Kann von jedem Mitglied erstellt und über einen selbst gewählten Kanal geteilt werden.
- Öffnen des Links oder Scannen des QR-Codes zeigt die Kontaktanfrage und die für die Identitätsprüfung erforderlichen Angaben.
- Die Empfängerseite muss die Anfrage ausdrücklich annehmen.
- Die Einladung gewährt keinen automatischen Gruppenbeitritt und keine Datei- oder Chatfreigabe.
- Einladungstoken müssen kryptografisch zufällig, zweckgebunden, zeitlich begrenzt und widerrufbar sein.
- Ablaufzeit, Einmal-/Mehrfachverwendung, Widerruf und Replay-Schutz werden vor Implementierung spezifiziert.
- Einladungen funktionieren ohne zentralen Einlösedienst: Der Token wird direkt zwischen den beteiligten Apps geprüft. Ist das Gegenüber nicht direkt erreichbar, kann die Anfrage nicht über einen Server zugestellt oder zwischengespeichert werden.

## 4. Gruppeneinladung und Gruppenbeitritt

- Gruppeneinladungen können entsprechend den Gruppenrechten vom Inhaber, Administratoren oder – wenn freigegeben – Mitgliedern erstellt werden.
- Die eingeladene Person sieht eine verständliche Vorschau und entscheidet bewusst, ob sie beitreten möchte.
- Nach ausdrücklichem Beitritt wird sie entsprechend der Gruppenregel Mitglied; eine zusätzliche Annahmerunde durch den Inhaber ist nicht vorgesehen.
- Gruppenbeitritt öffnet keine persönlichen Dateibereiche. Dateifreigaben bleiben separat und werden vom jeweiligen Eigentümer kontrolliert.
- Private Gruppen werden nicht global gesucht oder gelistet. Auch öffentliche Gruppen besitzen ohne zentrale Verzeichnisinfrastruktur keine globale Suchbarkeit; der Zugang erfolgt über konkrete Einladungen bzw. direkte lokale Wege.
- Gruppenrollen, Inhabernachfolge und Ivy-Regeln sind im Handoff dokumentiert.

## 5. Schutz von Einladungslinks und QR-Codes

- Kryptografisch sichere Zufallswerte mit ausreichender Entropie.
- Token ist an genau einen Zweck und – bei Gruppeneinladungen – an eine konkrete Gruppe gebunden.
- Zeitliche Begrenzung und Widerruf sind vorgesehen; konkrete Laufzeiten werden noch festgelegt.
- Standardvorschlag: Gruppeneinladung einmalig; Mehrfachverwendung nur nach bewusster Freigabe mit begrenzter Nutzung.
- Wiederholte Einlösung darf keine doppelten Kontakte, Mitgliedschaften oder Seiteneffekte erzeugen.
- Der vollständige Token darf nicht in Diagnose- oder Anwendungslogs erscheinen.
- Die Prüfung erfolgt direkt zwischen den beteiligten Geräten; es gibt keinen serverseitigen Token-Hash-Dienst oder zentralen Einlösedienst.

## 6. Geräteidentität und neues Gerät

Jede Installation erhält eine eigene interne Geräte-ID und ein eigenes kryptografisches Geräteschlüsselpaar. Der private Schlüssel bleibt auf dem Gerät und wird mit Android-Sicherheitsfunktionen geschützt.

Bevorzugter Ablauf, wenn ein vertrauenswürdiges Gerät noch verfügbar ist:

1. Neues Gerät erzeugt eigene Geräte-ID und eigene Schlüssel.
2. Neues Gerät zeigt eine kurzlebige QR-Kopplungs-Challenge.
3. Ein bereits vertrauenswürdiges Gerät scannt den Code.
4. Beide Geräte authentisieren den direkten Kopplungsvorgang.
5. Das bestehende Gerät zeigt das neue Gerät an und verlangt eine ausdrückliche Bestätigung.
6. Das Altgerät stellt den neuen öffentlichen Geräteschlüssel vor; die jeweilige Kontaktbindung entsteht erst durch individuelle Annahme.
7. Private Geräteschlüssel werden nicht kopiert.

Verbindlich seit 14.12.: Jeder bestehende Kontakt bestätigt jedes neue Gerät einzeln und ausdrücklich. Eine Kopplungsbestätigung auf dem Altgerät ist nur eine Vorstellung und vererbt keine Kontaktfreigaben. Ein neuer Gerätename oder dieselbe Profilzuordnung reicht niemals als Vertrauensnachweis.

## 7. Geräteübersicht und Verlust

In den Einstellungen ist eine verständliche Seite **„Meine Geräte“** vorgesehen:

- Anzeigename und Gerätetyp;
- aktuelles Gerät eindeutig markieren;
- neues Gerät hinzufügen;
- Gerät entfernen bzw. als verloren melden;
- Sicherheitsmeldung bei neu hinzugefügten Geräten.

Wird ein Gerät entfernt oder als verloren gemeldet:

- lokale Sperre sofort setzen;
- zukünftige Sitzungen mit diesem Schlüssel ablehnen;
- Widerrufsinformation signiert und bei nächster direkter Verbindung an Kontakte verteilen;
- keine neuen Nachrichten-/Dateischlüssel oder Freigaben an das widerrufene Gerät ausgeben;
- erforderliche Schlüssel für zukünftige Einzel- und Gruppenkommunikation erneuern;
- bereits gespeicherte oder entschlüsselte Inhalte können nicht zuverlässig fern gelöscht werden.

**Grenze ohne zentrale Infrastruktur:** Offline-Kontakte erfahren von einem Widerruf erst, wenn eine direkte Synchronisierung möglich ist. Eine sofortige globale Widerrufszustellung wird nicht versprochen.

## 8. Wiederherstellung ohne vertrauenswürdiges Gerät

Ohne Telefonnummer, E-Mail-Adresse oder einen unabhängigen Identitätsnachweis muss eine Wiederherstellung vor dem Geräteverlust vorbereitet werden.

Die separate verschlüsselte Profil-Recovery-Datei ist beschlossen; siehe [Recovery-Spezifikation](ARCHITEKTUR_RECOVERY_ROTATION_UND_BACKUP.md). Sie ist kein Kontaktbackup und gewährt keine Gerätefreigaben. Vorgesehen ist ein freiwilliges Wiederherstellungspaket:

- lokal erzeugt und vom Nutzer selbst sicher aufbewahrt;
- enthält nur die nach gesondertem Kryptografieentwurf erforderlichen verschlüsselten Wiederherstellungsdaten;
- wird weder an PEERfect noch an einen Server übertragen;
- muss bei sicherheitsrelevanten Schlüsseländerungen kontrolliert erneuert werden können;
- nach erfolgreicher Wiederherstellung wird ein neues Gerät mit neuen Geräteschlüsseln registriert; alte Geräte werden widerrufen, soweit dies kryptografisch autorisiert möglich ist.

Wer alle vertrauenswürdigen Geräte und das gültige Wiederherstellungspaket verliert, kann nicht sicher als bisheriger Kontoinhaber authentifiziert werden. Dann ist eine neue Identität mit erneuter Kontaktbestätigung erforderlich. Keine Support-Hintertür und kein unsicherer Reset über den Anzeigenamen.

## 9. Datenschutz und Datenhaltung

- Kontakte, Einladungen, Gerätebeziehungen und ausstehende Nachrichten werden lokal auf den beteiligten Geräten verwaltet.
- Keine zentrale Konto-/Namensdatenbank, kein Signalisierungsdienst, kein zentraler Einlösedienst und keine zentrale Nachrichtenwarteschlange.
- Keine Chattexte, Dateiinhalte oder privaten Schlüssel werden an einen Vermittlungsdienst übertragen; ein solcher Dienst ist nicht Bestandteil der Architektur.
- Der Nutzer kann einen externen Kanal zum Teilen eines Links selbst wählen. Dieser Kanal liegt außerhalb von PEERfect und darf nicht als PEERfect-Kommunikationsweg vorausgesetzt werden.
- Vollständige Anonymität gegenüber den jeweils verwendeten Netzwerken oder freiwillig genutzten externen Kanälen wird nicht behauptet.

## 10. Offene technische Prüfungen vor Implementierung

1. Einladungspaket und Tokenformat einschließlich Ablauf, Widerruf und Replay-Schutz.
2. Direkter Austausch aktueller Netzwerkparameter ohne zentrale Signalisierung.
3. Bindung der Kontaktannahme an Geräte-Fingerprint und SecureSession.
4. Einzelbestätigung verbindlich; Schlüsselwechsel und Rotation siehe Recovery-Spezifikation, Review offen.
5. Recovery-Format und Schutz des Wiederherstellungspakets spezifiziert; Bibliotheks-/Gerätetest offen.
6. Signierte Widerrufe und deren dezentrale Verteilung.
7. Direkte lokale Discovery über NSD, Wi-Fi Direct und Bluetooth auf realen Android-Geräten.
8. Gruppenbeitritt und Gruppen-Schlüsselwechsel ohne zentrale Infrastruktur.

**Status:** Drei Kontaktwege und ausdrückliche Empfängerbestätigung sind festgelegt. Globale Nutzer-/Gruppensuche und zentrale Vermittlung sind ausgeschlossen. Kryptografische Details, Wiederherstellung und praktische Android-Kompatibilität bleiben offen. Keine App-Implementierung, Builds oder GitHub Actions gestartet.
