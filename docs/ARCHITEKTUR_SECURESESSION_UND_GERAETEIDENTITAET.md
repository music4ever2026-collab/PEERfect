# PEERfect – Sicherheitsarchitektur der SecureSession

**Stand:** 14.12.2026  
**Arbeitsbranch:** `development`  
**Status:** Architekturentwurf und technische Recherche; keine Implementierung, keine Builds, keine GitHub Actions.  
**Geltungsbereich:** Geräteidentität, gegenseitige Authentisierung, TLS 1.3, Android Keystore, Schlüsselwechsel/Widerruf, Replay-Schutz, Sitzungswiederaufnahme und Bedrohungsmodell.

---

## 1. Ziel und verbindliche Systemgrenzen

Die `SecureSession` ist die einzige Sicherheitsgrenze zwischen einem direkten Transportadapter und den PEERfect-Funktionen. Ping, Einzelchat, Gruppenkommunikation, Anrufe und Dateiübertragung dürfen ausschließlich über eine vollständig authentisierte SecureSession auf Anwendungsdaten zugreifen.

Verbindliche Vorgaben:

- Direkte App-to-App-Verbindung zwischen den beteiligten PEERfect-Geräten.
- Kein zentraler PEERfect-Server, kein Kontakt-/Namensverzeichnis, kein zentraler Signalisierungsdienst.
- Kein STUN, TURN, Relay, Cloud-Fallback, Rendezvous, DHT oder Bootstrap-Dienst.
- Keine automatische Vertrauensübernahme aus IP-Adresse, Port, Gerätename, mDNS/NSD, WLAN, Wi-Fi Direct oder Bluetooth.
- Keine selbst entwickelte Kryptografie und keine beliebigen Zertifikate.
- Bei fehlender direkter Route warten; Nachrichten und Transferzustände bleiben lokal geschützt.
- Ein anderer direkter Transport darf erst nach vollständiger neuer Authentisierung übernehmen.
- Keine Builds oder GitHub Actions im Rahmen dieser Konzeptarbeit.

**Wichtige technische Grenze:** Ohne zentrale oder anderweitige erreichbare Widerrufsinfrastruktur kann eine Widerrufsinformation nicht sofort alle gerade offline befindlichen Kontakte erreichen. PEERfect kann lokal sofort sperren und Widerrufe signiert bei der nächsten direkten Verbindung verteilen; eine globale Echtzeit-Widerrufsgarantie wäre unter den Vorgaben falsch.

---

## 2. Begriffe und Identitätsmodell

Die Identität wird in drei Ebenen getrennt:

1. **PEERfect-Profilidentität:** Eine zufällige, interne Kennung für das logische Nutzerprofil. Sie ist kein Beweis und kein öffentliches Suchmerkmal.
2. **Geräteidentität:** Jedes installierte PEERfect-Gerät besitzt eine eigene zufällige Geräte-ID und ein eigenes kryptografisches Schlüsselpaar.
3. **Kontaktvertrauen:** Das lokale Gerät speichert explizit bestätigte Profil-/Gerätekennungen, öffentliche Schlüssel, Schlüsselversionen, Fingerprints, Freigabestatus und Widerrufsinformationen.

Eine Geräte-ID wird zufällig und unabhängig vom Anzeigenamen, der IP-Adresse und der Bluetooth-Adresse erzeugt. Der öffentliche Schlüssel-Fingerprint ist der kryptografische Identitätsanker. Eine Geräte-ID allein ist nicht vertrauenswürdig.

### Mehrere Geräte pro Nutzer

Für die erste sichere Ausbaustufe wird jedes Gerät als eigenständiger kryptografischer Endpunkt geführt. Ein Kontaktprofil kann mehrere ausdrücklich bestätigte Geräte enthalten. Ein neues Gerät erhält niemals allein durch denselben Anzeigenamen Zugriff.

Vorgesehener Ablauf:

- Neues Gerät erzeugt eigene Geräte-ID und eigene Schlüssel.
- Das neue Gerät wird über einen bestehenden, bereits authentisierten direkten Kontaktweg oder einen persönlichen QR-Austausch vorgestellt.
- Das neue Gerät muss ausdrücklich als zusätzliches Gerät bestätigt werden.
- Die Bestätigung bindet die neue Geräte-ID und den vollständigen öffentlichen Schlüssel-Fingerprint.
- Die Gerätefreigabe wird lokal protokolliert und bei nächster direkter Verbindung mit betroffenen Kontakten synchronisiert.
- Ohne gültigen Autorisierungsnachweis bzw. erforderliche Bestätigung bleibt das Gerät unbekannt.

**Verbindliche Produktentscheidung – Einzelbestätigung pro Kontakt:**

- Jedes neue Gerät ist eine eigenständige kryptografische Identität und startet bei allen Kontakten als unbekannt.
- **Jeder bestehende Kontakt muss das neue Gerät einzeln und ausdrücklich freigeben.** Eine Freigabe durch einen anderen Kontakt oder durch das bisherige Gerät gilt nicht automatisch für weitere Kontakte.
- Die Freigabe bindet mindestens die neue Geräte-ID und den vollständigen öffentlichen Schlüssel-Fingerprint an genau den bestätigenden Kontakt.
- Ein bereits vertrauenswürdiges Gerät darf die Vorstellung des neuen Geräts über einen authentisierten direkten Kontaktweg übermitteln. Diese Vorstellung ersetzt niemals die eigene Bestätigung durch den jeweiligen Kontakt.
- Bis zur individuellen Bestätigung gibt es keine SecureSession und keinen Zugriff des neuen Geräts auf Chat-, Gruppen-, Anruf- oder Dateidaten dieses Kontakts.
- Eine Profil-Root-Key-Delegation oder globale Vertrauensvererbung wird nicht verwendet. Auch spätere Änderungen daran benötigen eine neue ausdrückliche Architekturentscheidung.

Diese Regel erhöht den Einrichtungsaufwand, verhindert aber, dass die Kompromittierung oder unberechtigte Freigabe eines einzelnen Geräts automatisch alle Kontakte freischaltet.

---

## 3. Schlüsselmaterial und Android Keystore

### 3.1 Geräteschlüssel

Empfohlener Kandidat für den langlebigen Geräteidentitäts-/Signaturschlüssel:

- EC auf NIST P-256 / `secp256r1`.
- Signatur: `SHA256withECDSA`.
- Erzeugung über `KeyPairGenerator` mit Provider `AndroidKeyStore` und `KeyGenParameterSpec`.
- Zweck auf Signatur begrenzen, sofern die gewählte TLS-Integration dies erlaubt.
- Privater Schlüssel nicht exportierbar.
- Stärksten verfügbaren Schutz verwenden; StrongBox bevorzugen, wenn unterstützt und praktikabel, andernfalls TEE/Keystore-Schutz.
- Hardware-Schutzstatus pro Gerät erfassen, nicht als universell vorhanden voraussetzen.

Android dokumentiert EC-P-256-Schlüsselerzeugung, die Einschränkung erlaubter Schlüsseloperationen und die Nicht-Exportierbarkeit des privaten Schlüsselmaterials. StrongBox ist optional und geräteabhängig. Siehe offizielle Referenzen in Abschnitt 14.

**Wichtig:** TLS-Schlüsselverwendung, AndroidKeyStore-KeyManager-Kompatibilität und die Zertifikatsausgabe des Geräts müssen in einem späteren isolierten Machbarkeitstest geprüft werden. Der Architekturentwurf behauptet noch keine getestete Interoperabilität.

### 3.2 Trennung der Schlüsselzwecke

Nicht denselben Schlüssel unkontrolliert für alle Zwecke verwenden. Mindestens logisch getrennt halten:

- Geräteidentitäts-/TLS-Authentisierungsschlüssel.
- Kurzlebige Sitzungsschlüssel, die TLS intern aushandelt.
- Lokale Datenverschlüsselungsschlüssel für ausstehende Nachrichten und sensible lokale Metadaten.
- Optionale Recovery-Geheimnisse bzw. Wiederherstellungsschlüssel.

Der TSL1-Lizenz-Public-Key und der APK-Signaturschlüssel sind davon vollständig getrennt. Sie werden nicht als PEERfect-Geräteidentität verwendet.

### 3.3 Geräteaustausch und Schlüsselverlust

- Private Geräteschlüssel werden nicht als Klartext exportiert oder zwischen Geräten kopiert.
- Ein Ersatzgerät erzeugt neue Schlüssel und erhält eine neue Geräte-ID.
- Alte Schlüssel werden nach bestätigtem Wechsel widerrufen.
- Ein verschlüsseltes Recovery-Paket darf keine heimliche Hintertür und keinen serverseitigen Reset schaffen.
- Wenn kein vertrauenswürdiges Gerät und kein vorbereitetes Recovery-Geheimnis mehr existiert, ist eine sichere Wiederherstellung der alten Geräteidentität nicht möglich. Dann ist eine neue Identität mit erneuter Kontaktbestätigung erforderlich.
- Ein Backup der App-Daten darf nicht dazu führen, dass ein nicht exportierbarer Keystore-Schlüssel als wiederhergestellt angenommen wird.

---

## 4. Gegenseitige Geräteauthentisierung

Jeder Transportkandidat beginnt als **nicht vertrauenswürdig**. Vor Zugriff auf irgendeinen Feature-Kanal müssen beide Seiten folgende Bedingungen erfüllen:

1. TLS-Handshake erfolgreich und TLS-Version gemäß Richtlinie.
2. Beide Seiten weisen ihre Geräteidentität gegenseitig nach.
3. Der vorgelegte öffentliche Schlüssel passt exakt zum lokal gespeicherten, zuvor bestätigten Kontakt-/Geräteschlüssel.
4. Geräte-ID und Schlüsselversion stimmen mit dem bestätigten Kontakt-Datensatz überein.
5. Schlüssel ist lokal nicht widerrufen, gesperrt oder abgelaufen.
6. Protokollversion und unterstützte Sicherheitsparameter sind kompatibel.
7. Der anschließende PEERfect-Session-Handshake ist frisch und an genau diese Verbindung gebunden.

Ein erfolgreicher Bluetooth-Pairing-Vorgang, eine NSD-Antwort, ein bekanntes WLAN oder eine bekannte IP-Adresse ersetzt keinen dieser Schritte.

### Kontaktannahme und Erstvertrauen

- QR-Code ist der bevorzugte Weg für einen persönlichen Austausch.
- Ein persönlicher Einladungslink darf nur eine Anfrage auslösen, nicht automatisch Vertrauen herstellen.
- Bei einem Link muss die Identität des Einladenden über einen bereits vertrauenswürdigen Weg bzw. einen unabhängig vergleichbaren Fingerprint bestätigt werden.
- Lokale Geräteerkennung darf einen Kontaktkandidaten anzeigen, aber niemals automatisch als Kontakt registrieren.
- Der Empfänger muss die Anfrage ausdrücklich annehmen.
- Der bestätigte Fingerprint wird danach unveränderlich an diesen Kontakt-/Geräteeintrag gebunden, bis ein nachvollziehbarer Schlüsselwechsel bestätigt wird.

---

## 5. TLS 1.3 und Zertifikatsbindung

### 5.1 Bevorzugte technische Richtung

Für direkte TCP-Sockets wird die Android-Plattformimplementierung über standardisierte JSSE-APIs untersucht:

- `SSLContext`
- `SSLSocket` / `SSLServerSocket`
- `KeyManagerFactory`
- `X509TrustManager` bzw. eine sorgfältig geprüfte Erweiterung
- Android Keystore als private Schlüsselquelle

Android dokumentiert TLS 1.3 für `SSLContext`, `SSLSocket` und `SSLEngine` ab API 29 (Android 10). Die Plattform nutzt Conscrypt als TLS-/Kryptografieimplementierung. Es sollen öffentliche Plattform-APIs verwendet werden, keine internen Conscrypt-Klassen.

**Verbindliche Produktentscheidung:** PEERfect unterstützt Android **10 (API 29) und höher**. API 29 ist die Mindestversion, damit TLS 1.3 über die öffentlichen Android-JSSE-APIs als einheitliche Grundlage vorausgesetzt werden kann. SecureSession verlangt TLS 1.3; ein stiller Downgrade auf TLS 1.2 oder ein unsicherer Ersatzpfad ist ausgeschlossen. Geräte unter Android 10 werden nicht unterstützt.

### 5.2 Gegenseitige TLS-Authentisierung

Beide Rollen müssen authentisieren:

- TLS-Serverseite verlangt ein gültiges Client-Zertifikat (Client Authentication / mTLS).
- TLS-Clientseite prüft das Server-Zertifikat.
- Beide Seiten prüfen die präsentierte Zertifikatsidentität gegen den zuvor bestätigten PEERfect-Schlüssel.
- Unbekannte, abweichende, abgelaufene oder widerrufene Schlüssel führen zum Abbruch.

### 5.3 Zertifikatsbindung / Pinning

Das Zertifikat ist Transportmaterial, nicht die alleinige Vertrauensquelle. Maßgeblich ist der lokal bestätigte öffentliche Geräteschlüssel bzw. dessen SHA-256-SPKI-Fingerprint.

Prüfregeln:

- Exakter Abgleich des SPKI-Fingerprints mit dem Kontakt-Datensatz.
- Zertifikat muss zeitlich gültig sein.
- Erwartete Schlüsselart und Kurve müssen stimmen.
- Signatur und Zertifikatsstruktur müssen korrekt geprüft werden.
- Schlüsselverwendungszweck muss zum Einsatz passen.
- Geräte-ID und Schlüsselversion müssen zusätzlich im PEERfect-Protokoll mit dem bestätigten Kontakt-Datensatz übereinstimmen.
- Keine Trust-all-Implementierung, kein Akzeptieren beliebiger selbstsignierter Zertifikate und kein stilles Überspringen von Prüfungen.
- Bei selbstsignierten Geräte-Zertifikaten darf die Vertrauensprüfung ausschließlich über den zuvor bestätigten, exakt gepinnten Schlüssel erfolgen; die konkrete TrustManager-Implementierung muss separat sicherheitsgeprüft werden.

**Offener Machbarkeitspunkt:** Android Keystore kann für asymmetrische Schlüssel ein X.509-Zertifikat bereitstellen; die konkrete Einbindung in einen beidseitigen TLS-KeyManager und eine sichere Pin-Prüfung muss auf der minimal unterstützten Android-Version nachgewiesen werden. Kein Zertifikats- oder TLS-Code wird vor diesem Test freigegeben.

### 5.4 Bibliotheksbewertung

| Kandidat | Bewertung für PEERfect |
|---|---|
| Android JSSE / Conscrypt über öffentliche APIs | Bevorzugter Ausgangspunkt. Systemnah, TLS 1.3 ab API 29, kein zusätzlicher Netzwerkdienst. |
| OkHttp | Für HTTP-Clients nützlich, aber kein notwendiger Kernbaustein für rohe direkte TLS-Sockets. Nur bei einem konkreten Bedarf erneut prüfen. |
| Externe TLS-/Crypto-Bibliothek | Nur bei nachgewiesener Plattformlücke und vollständigem Sicherheitsreview. Kein zusätzlicher Relay-/Cloud-Dienst und keine undurchsichtige Kryptografie-Abstraktion. |
| Selbst implementiertes TLS / eigene Kryptografie | Ausgeschlossen. |

---

## 6. SecureSession-Protokoll und Sitzungszustand

Die Session erhält nach erfolgreicher Authentisierung mindestens:

- lokale und entfernte Geräte-ID;
- bestätigte Kontakt-/Profilreferenz;
- Fingerprint und Schlüsselversion beider Geräte;
- TLS-Version und ausgehandelte Cipher Suite;
- eindeutige zufällige Session-ID;
- Protokollversion;
- Erstellungszeit und lokale Ablaufgrenze;
- Transporttyp und direkte Route;
- Status: `CONNECTING`, `AUTHENTICATING`, `SECURE`, `ACTIVE`, `DEGRADED`, `WAITING`, `CLOSED`;
- letzte erfolgreich authentisierte Aktivität.

### Session-Aufbau

1. Direkten Kandidaten finden.
2. Transportkanal öffnen, zunächst ohne Vertrauen.
3. TLS 1.3 vollständig aushandeln und gegenseitig authentisieren.
4. Zertifikats-/SPKI-Fingerprint beidseitig gegen bestätigte Geräteidentität prüfen.
5. PEERfect-Protokollversion, Geräte-ID, Schlüsselversion und Kontaktfreigabe prüfen.
6. Frische Session-ID und Challenge-/Nonce-Werte innerhalb des geschützten Kanals austauschen.
7. Beide Seiten bestätigen die Sessionparameter innerhalb desselben TLS-Kanals.
8. Erst danach Feature-Kanäle freigeben.

Ein Wechsel des Transportweges ist immer eine neue SecureSession mit neuer Authentisierung. Es werden keine TLS-Sitzungsdaten oder Vertrauensentscheidungen von einem alten Transport blind übernommen.

### TLS 0-RTT

TLS 1.3 Early Data / 0-RTT wird für PEERfect nicht verwendet. Feature-Nachrichten werden erst nach abgeschlossenem vollständigem Handshake gesendet. RFC 8446 dokumentiert die schwächeren Replay-Eigenschaften von 0-RTT.

---

## 7. Replay-, Manipulations- und Duplikatschutz

TLS schützt den laufenden Kanal; die PEERfect-Anwendung benötigt zusätzlich eindeutige Nachrichten- und Transaktionsregeln, besonders bei Wiederverbindung.

Jede Anwendungsnachricht erhält:

- Protokollversion;
- eindeutige Nachrichten-/Transaktions-ID;
- Session-ID;
- Sender- und Empfänger-Geräte-ID;
- monotonen Sequenzzähler je Richtung und Session;
- Nachrichtentyp;
- begrenzte Gültigkeits-/Ablaufregel;
- Nutzdatenlänge und Integritätsprüfung innerhalb des geschützten Protokolls.

Regeln:

- Nachrichten außerhalb der erwarteten Session oder Sequenz werden abgewiesen.
- Bereits verarbeitete Nachrichten-IDs werden dedupliziert.
- Eine alte Ping-Antwort darf nur auf eine noch offene Anfrage mit exakt passender Nonce/Request-ID reagieren.
- Zeitstempel allein sind kein Replay-Schutz; Geräteuhren können falsch sein. Nonces, Session-Bindung und Sequenzzähler sind maßgeblich.
- Zähler dürfen bei einer neuen Session nicht unkontrolliert aus einer alten Session weiterverwendet werden.
- Datei-Chunks besitzen Transfer-ID, Chunk-Index, erwartete Länge und Hash; bestätigte Chunks werden nach Wiederverbindung erneut verifiziert.
- Ein Retry muss dieselbe logische Nachrichten-ID behalten, damit eine bereits angenommene Operation nicht doppelt ausgeführt wird.
- Sicherheitskritische Aktionen (z. B. Rechteänderung, Widerruf, Gruppenverwaltung) müssen zusätzlich idempotente Transaktions-IDs und klare Bestätigungszustände besitzen.

Die konkreten Nachrichtenformate und Serialisierung müssen eindeutig, kanonisch und versionsgebunden spezifiziert werden. Keine selbst erfundenen kryptografischen Primitive.

---

## 8. Schlüsselwechsel, Ablauf und Widerruf

### 8.1 Regulärer Schlüsselwechsel

- Neue Schlüssel werden im Keystore erzeugt; alte private Schlüssel werden nicht exportiert.
- Schlüsselversion wird monoton erhöht.
- Der neue öffentliche Schlüssel wird über eine bereits authentisierte Session angekündigt.
- Der Empfänger prüft die Ankündigung gegen die bisher bestätigte Identität und zeigt eine verständliche Änderung an.
- Ein neuer Schlüssel wird erst nach gültiger Bestätigung als vertrauenswürdig gespeichert.
- Ein unerwarteter Wechsel, ein Rücksprung auf eine ältere Version oder ein nicht verifizierbarer Wechsel führt zu `UNKNOWN` bzw. Verbindungsabbruch und einer Sicherheitswarnung.
- Alte öffentliche Schlüssel können für die Prüfung historischer Signaturen aufbewahrt werden; sie dürfen nicht mehr für neue Sitzungen zugelassen werden.

### 8.2 Widerruf verlorener/kompromittierter Geräte

- Nutzer kann ein Gerät lokal sofort sperren.
- Gesperrte Geräte dürfen auf diesem Gerät keine neue Session mehr aufbauen.
- Widerrufsinformation enthält Geräte-ID, Fingerprint, Schlüsselversion, Widerrufsgrund, monotone Widerrufsnummer und Signatur eines noch autorisierten Geräts bzw. des später festgelegten Profil-Vertrauensankers.
- Widerrufe werden bei der nächsten direkten authentisierten Verbindung an Kontakte verteilt.
- Empfänger speichern Widerrufe dauerhaft und weisen ältere Statusstände zurück.
- Eine Wiederaufnahme mit widerrufenem Schlüssel ist verboten.
- Bereits heruntergeladene Nachrichten/Dateien können durch Widerruf nicht zuverlässig fern gelöscht werden.

**Unvermeidbare Grenze:** Ein Kontakt, der seit dem Widerruf keine direkte Verbindung mit einem informierten Gerät hatte, kann den neuen Widerruf noch nicht kennen. Ohne zentrale Infrastruktur gibt es keinen globalen sofortigen Widerruf. Diese Unsicherheit muss in UI und Sicherheitsmodell ehrlich benannt werden.

### 8.3 Schlüsselgültigkeit

Es wird kein unbegrenztes Schlüsselvertrauen empfohlen. Vorläufiger Richtwert zur Diskussion:

- regelmäßige Rotation des Geräte-Authentisierungsschlüssels nach festgelegtem Lebenszyklus;
- sofortige Rotation bei Verdacht auf Kompromittierung;
- kurze Gültigkeit von Transport-/Sitzungsschlüsseln durch TLS;
- neue Schlüsselversionen mit monotoner Versionsnummer;
- Ablaufdaten allein ersetzen keine Widerrufsliste.

Ein konkretes Zeitintervall wird erst nach Bedrohungsmodell, Nutzungshäufigkeit, Recovery-Verfahren und Gerätekompatibilität festgelegt. NIST SP 800-57 empfiehlt die Festlegung geeigneter Cryptoperiods und die zeitnahe Sperrung kompromittierter Schlüssel.

---

## 9. Verbindungsabbruch und sichere Wiederaufnahme

Bei Abbruch, Netzwechsel, Prozessende oder Transportwechsel:

1. Alte SecureSession als nicht mehr aktiv markieren.
2. Alle alten Session-IDs, Nonces und Sequenzkontexte für neue Nachrichten sperren.
3. Nicht bestätigte Nachrichten bleiben lokal verschlüsselt und behalten ihre logische Nachrichten-ID.
4. Direkte Discovery darf neue Kandidaten liefern; sie verleiht kein Vertrauen.
5. Neue TLS-Verbindung vollständig aufbauen und beide Geräte erneut authentisieren.
6. Neue Session-ID, neue Nonces und neue Sequenzräume erzeugen.
7. Nachrichten erst nach erfolgreicher Deduplizierungs-/Empfangsprüfung erneut senden.
8. Dateien nur anhand bestätigter Transfer-ID, verifizierter Chunk-Hashes und bestätigter Offsets fortsetzen.
9. Ein unbekannter oder widerrufener Schlüssel stoppt die Wiederaufnahme.

Ein Transportwechsel darf keine doppelte Zustellung verursachen. Die Anwendung muss zwischen „gesendet“, „vom Gegenüber authentisiert empfangen“, „dauerhaft angenommen“ und „fachlich verarbeitet“ unterscheiden.

---

## 10. Bedrohungsmodell

| Bedrohung | Schutz / erwartetes Verhalten |
|---|---|
| Fremdes Gerät gibt sich als Kontakt aus | Gegenseitige TLS-Authentisierung plus exakter Schlüssel-Fingerprint; unbekanntes Gerät abweisen. |
| IP-Adresse oder Port manipuliert | Adresse ist nur Transportkandidat; Identität wird kryptografisch geprüft. |
| Bluetooth-Gerät ausgetauscht | Bluetooth-Link ist kein PEERfect-Vertrauen; Schlüsselprüfung schlägt fehl. |
| Man-in-the-Middle | TLS 1.3 mTLS und exakte Bindung an zuvor bestätigte Geräteschlüssel; bei Abweichung Abbruch. |
| Replay einer alten Nachricht | Session-ID, Nonce, Sequenzzähler, Ablaufregel und Deduplizierung. |
| Veraltete Ping-Antwort | Exakte offene Request-ID/Nonce und kurze Gültigkeit; sonst verwerfen und Status Unbekannt. |
| Zertifikat manipuliert/abgelaufen | Zertifikatsstruktur, Signatur, Gültigkeit und Pin prüfen; kein Fallback auf beliebige CA/Trust-all. |
| Schlüssel kompromittiert | Sofortige lokale Sperre, Schlüsselwechsel und signierter Widerruf; Verteilung nur bei nächster direkter Verbindung. |
| Gerät gestohlen | Keystore-Hardwarebindung und ggf. Benutzer-Authentisierung; Gerät lokal/bei Kontakten widerrufen. Ein entsperrtes oder kompromittiertes Gerät bleibt ein Restrisiko. |
| Netzwerkwechsel | Alte Route verwerfen; neue direkte Discovery und vollständiger Session-Neuaufbau. |
| Doppelte Nachricht nach Retry | Stabile Nachrichten-ID, persistente Deduplizierung und idempotente Verarbeitung. |
| Manipulierter Datei-Chunk | Chunk-Hash und Transfermanifest prüfen; fehlerhafte Chunks verwerfen und erneut anfordern. |
| Veralteter Widerrufsstand eines Offline-Kontakts | Keine globale Aktualitätsgarantie ohne Infrastruktur; lokale Sperre sofort, signierte Widerrufssynchronisierung bei nächster direkter Verbindung. |

### Sicherheitsgrenzen

- Ein kompromittiertes Betriebssystem oder ein bereits entsperrtes, kontrolliertes Gerät kann trotz Keystore weiterhin legitime Schlüsseloperationen missbrauchen.
- Hardware-Backed Keystore verhindert nicht jeden Missbrauch durch Malware im autorisierten App-Prozess.
- Eine direkte Verbindung kann durch NAT, CGNAT, Firewall oder Android-Hintergrundregeln unmöglich bleiben.
- Widerrufe erreichen offline befindliche Kontakte nicht sofort.
- Bereits exportierte oder heruntergeladene Daten können nicht zuverlässig zurückgerufen werden.

---

## 11. Diagnose- und Fehlerverhalten

Die SecureSession gibt nur überprüfbare Zustände zurück:

- `IDENTITY_UNKNOWN`
- `IDENTITY_MISMATCH`
- `CERTIFICATE_EXPIRED`
- `KEY_REVOKED`
- `KEY_ROTATION_PENDING`
- `TLS_VERSION_UNSUPPORTED`
- `TLS_HANDSHAKE_FAILED`
- `PROTOCOL_VERSION_MISMATCH`
- `REPLAY_REJECTED`
- `SESSION_EXPIRED`
- `DIRECT_ROUTE_UNAVAILABLE`
- `NETWORK_CHANGED`

Fehler dürfen niemals durch Akzeptieren eines unbekannten Zertifikats, Downgrade, Relay oder fremden Dienst „repariert“ werden. Diagnoselogs enthalten keine privaten Schlüssel, Sitzungsschlüssel, Klartextnachrichten oder geheimen Einladungswerte.

---

## 12. Sicherheits- und Interoperabilitätstests vor Implementierungsfreigabe

Mit mindestens zwei realen Android-Geräten und später verschiedenen Herstellern:

1. Gültige gegenseitige TLS-1.3-Authentisierung.
2. Unbekanntes Zertifikat und unbekannter Geräteschlüssel.
3. Richtiger Kontakt, aber falsche Geräte-ID.
4. Falscher SPKI-Fingerprint.
5. Abgelaufenes und strukturell manipuliertes Zertifikat.
6. Widerrufener Schlüssel und ältere Schlüsselversion.
7. TLS-1.2-only-Gegenstelle, falls TLS 1.3 als Mindestanforderung bestätigt wird.
8. TLS-Handshake-Abbruch und Wiederholung.
9. Replay alter Ping-Anfrage und -Antwort.
10. Doppelte Nachrichten-ID über zwei Sessions.
11. Sequenzlücke und vertauschte Sequenznummer.
12. Netzwerkwechsel während einer aktiven Session.
13. Transportwechsel Bluetooth ↔ Wi-Fi Direct ↔ LAN, soweit vorhanden.
14. Dateiübertragung mit Abbruch mitten im Chunk und anschließender Wiederaufnahme.
15. Keystore-Schlüssel nicht verfügbar, invalidiert oder nach App-/Gerätewiederherstellung fehlend.
16. StrongBox vorhanden und nicht vorhanden.
17. Widerruf offline verteilen und nach Wiederverbindung synchronisieren.
18. Verlorenes Gerät und erneute Kontaktbestätigung eines Ersatzgeräts.

Tests werden dokumentiert; keine Build-/Action-Ausführung ohne ausdrückliche Freigabe.

---

## 13. Offene Entscheidungen vor Implementierung

1. **Erledigt:** Mindest-Android-Version ist Android 10 (API 29). TLS 1.3 ist verbindliche SecureSession-Mindestanforderung; kein stiller Downgrade.
2. **Erledigt:** Jedes neue Gerät muss von jedem bestehenden Kontakt einzeln freigegeben werden. Keine automatische Vertrauensübertragung und keine Profil-Root-Key-Delegation.
3. Schlüsselwechselintervall und Gültigkeitsdauer.
4. Konkrete Android-KeyStore-/JSSE-Kompatibilität mit gegenseitigem TLS und gepinnten selbstsignierten Geräte-Zertifikaten.
5. Exaktes Zertifikatsprofil (Key Usage, Extended Key Usage, Gültigkeit, Geräte-ID-Bindung).
6. Recovery-Paket und Umgang mit Verlust aller Geräte.
7. Wie werden signierte Widerrufe bei mehreren Kontakten priorisiert und synchronisiert?
8. Welche Session-/Nachrichtenlimits und Ablaufzeiten gelten für Ping, Chat, Gruppen und Dateiübertragung?

Bis diese Punkte geklärt und die TLS-/Keystore-Machbarkeit nachgewiesen sind, bleibt die Architektur ein Entwurf. Keine Implementierungsfreigabe.

---

## 14. Offizielle technische Referenzen

- Android Keystore: https://developer.android.com/privacy-and-security/keystore
- Android Cryptography Best Practices: https://developer.android.com/privacy-and-security/cryptography
- Android KeyGenParameterSpec: https://developer.android.com/reference/android/security/keystore/KeyGenParameterSpec
- Android StrongBox: https://developer.android.com/reference/android/security/keystore/KeyGenParameterSpec.Builder
- Android SSLContext / TLS 1.3: https://developer.android.com/reference/javax/net/ssl/SSLContext
- Android SSLSocket / TLS 1.3: https://developer.android.com/reference/javax/net/ssl/SSLSocket
- Android SSLEngine / TLS 1.3: https://developer.android.com/reference/javax/net/ssl/SSLEngine
- Android Conscrypt-Modul: https://source.android.com/docs/core/ota/modular-system/conscrypt
- Android TLS-Sicherheitsregeln: https://developer.android.com/privacy-and-security/security-best-practices
- TLS 1.3, RFC 8446: https://www.rfc-editor.org/rfc/rfc8446
- X.509 PKI / Zertifikatsprofil, RFC 5280: https://www.rfc-editor.org/rfc/rfc5280
- NIST SP 800-57 Part 1 Rev. 5 – Schlüsselmanagement: https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final

---

## 15. Ergebnis und Status

**Als Architekturvorschlag ausgearbeitet:** Geräteidentität, gegenseitige Authentisierung, Android Keystore, TLS 1.3/mTLS, Zertifikatsbindung, Mehrgeräte-Grundmodell, Schlüsselwechsel/Widerruf, Replay-Schutz, Session-Neuaufbau, Wiederaufnahme und Bedrohungsmodell.

**Bereits verbindlich entschieden:** Mindest-Android-Version Android 10 (API 29), TLS 1.3 als SecureSession-Mindestanforderung sowie Einzelbestätigung jedes neuen Geräts durch jeden bestehenden Kontakt.

**Noch nicht abschließend freigegeben:** Mehrgeräte-Delegation, konkrete Zertifikats-/TrustManager-Implementierung, Rotationstakt, Recovery und Widerrufsverteilung.

**Nicht durchgeführt:** App-Code, Bibliotheksintegration, Prototyp, Build, Tests oder GitHub Actions.

**Nächster Schritt:** Die offenen Produkt- und Sicherheitsentscheidungen gemeinsam festlegen. Danach kann ein eng begrenzter Machbarkeitstest für Android Keystore + gegenseitiges TLS 1.3 + exaktes Geräte-Key-Pinning geplant werden. Erst nach erfolgreichem Review wird die Implementierung freigegeben.


---

## 16. Rechercheergebnis – Android Keystore als TLS-Schlüsselquelle

**Recherche-Stand: 14.12.2026.** Dieser Abschnitt dokumentiert eine Quellcode-/Dokumentationsprüfung, keinen ausgeführten Geräte- oder Interoperabilitätstest.

### 16.1 Wesentliche technische Erkenntnis

Die geprüfte Conscrypt-TLS-Implementierung verwendet bei der lokalen Zertifikatsauswahl den öffentlichen JSSE-Vertrag `X509KeyManager`:

1. Conscrypt fordert einen passenden Client- bzw. Server-Alias an.
2. Es liest über `getPrivateKey(alias)` den `PrivateKey`-Verweis und über `getCertificateChain(alias)` die öffentliche Zertifikatskette.
3. Für den TLS-Stack wird der private Schlüssel über `OpenSSLKey.fromPrivateKeyForTLSStackOnly(...)` eingebunden.
4. Für nicht exportierbare JCA-Schlüssel sieht Conscrypt einen Wrapper vor, der Signatur-/Kryptografieoperationen an die `Signature`-/`Cipher`-Implementierung delegiert, welche den übergebenen Schlüssel akzeptiert.

Das ist der entscheidende Architekturhinweis: Der TLS-Stack muss den privaten Schlüssel nicht als PKCS#8-Bytes erhalten. Er kann mit dem Keystore-`PrivateKey`-Objekt arbeiten und die Signatur an den zuständigen JCA-Provider delegieren. Der Quellcode belegt diesen Integrationsweg in Conscrypt; er beweist allein noch nicht, dass jede OEM-Implementierung auf Android 10/API 29 ihn fehlerfrei unterstützt.

Referenzen:
- Conscrypt `NativeSsl.setCertificate` und Übergabe des PrivateKey-Verweises an den TLS-Stack: https://github.com/google/conscrypt/blob/master/common/src/main/java/org/conscrypt/NativeSsl.java
- Conscrypt `OpenSSLKey.fromPrivateKeyForTLSStackOnly`: https://android.googlesource.com/platform/external/conscrypt/+/02cbb48fb78f11bd9b52b41d0ff4f40482f1a07f/common/src/main/java/org/conscrypt/OpenSSLKey.java
- EC-Schlüssel-Wrapper und Delegation an JCA Signature/Cipher: https://android.googlesource.com/platform/external/conscrypt/+/2e7702f1/common/src/main/java/org/conscrypt/OpenSSLECPrivateKey.java
- Android Keystore: private Schlüsselmaterial ist nicht zugänglich; `KeyStore.getKey` liefert den Schlüsselverweis: https://developer.android.com/reference/android/security/keystore/KeyGenParameterSpec

### 16.2 Zertifikatserzeugung – wichtige Randbedingung

Android erzeugt für ein asymmetrisches Keystore-Schlüsselpaar einen X.509-Zertifikatseintrag. Ohne Attestierungsanforderung kann dieser selbstsigniert sein. Die Android-Dokumentation nennt aber Bedingungen für eine gültige Selbstsignatur: Der Schlüssel muss zum Signieren berechtigt sein, die Verwendung darf nicht an eine Benutzer-Authentisierung gebunden sein, der Schlüssel muss zum Signaturzeitpunkt gültig sein und ein geeigneter Digest muss freigegeben sein.

Für PEERfect folgt daraus:

- Der Geräteschlüssel muss TLS-Signaturen ohne interaktive Biometrie-/PIN-Abfrage im Hintergrund ausführen können. Das ist eine bewusste Produkt-/Sicherheitsabwägung; Gerätesperre und Android Keystore bleiben dennoch aktiv.
- `PURPOSE_SIGN` und mindestens der für ECDSA P-256 benötigte Digest SHA-256 müssen zugelassen sein.
- Die erzeugte Zertifikatskette und die tatsächliche Selbstsignatur müssen zur Laufzeit geprüft werden; ein vorhandenes Zertifikat ist nicht automatisch ein gültig selbstsigniertes Zertifikat.
- Zertifikatssubjekt, Seriennummer, Gültigkeitszeitraum und Key-Usage müssen explizit geprüft bzw. passend erzeugt werden. Der Android-generierte Standardzertifikatseintrag darf nicht ungeprüft als vollständiges PEERfect-Zertifikatsprofil gelten.
- Das Zertifikat ist nur Transportmaterial. Die eigentliche Vertrauensentscheidung bleibt der exakte SPKI-Fingerprint-Abgleich gegen den zuvor individuell freigegebenen Kontakt-Geräteschlüssel.

Referenzen:
- Android `KeyGenParameterSpec`, X.509-Eintrag, Selbstsignatur und Bedingungen: https://developer.android.com/reference/android/security/keystore/KeyGenParameterSpec
- Android Keystore – Erzeugung und Nicht-Exportierbarkeit: https://developer.android.com/privacy-and-security/keystore

### 16.3 KeyManager-Strategie

Die Architektur wird für den Machbarkeitstest präzisiert:

- **Erster Prüfpfad:** Standard-`KeyManagerFactory` mit dem Android-Keystore-Eintrag; prüfen, ob der auf Android 10/API 29 verfügbare Provider den erwarteten Alias, die Zertifikatskette und den nicht exportierbaren EC-Schlüssel korrekt bereitstellt.
- **Kontrollierter Alternativpfad:** eigener öffentlicher `X509ExtendedKeyManager`, der ausschließlich den zuvor ausgewählten Keystore-Alias liefert und `getPrivateKey` direkt aus `KeyStore.getKey(alias, null)` zurückgibt. Er darf keine privaten Schlüsselbytes erzeugen, serialisieren oder zwischenspeichern.
- Beide Rollen müssen abgedeckt sein: Client-Authentisierung und Server-Authentisierung mit verpflichtender Client-Authentisierung auf der Serverseite.
- Keine internen/versteckten Conscrypt-Klassen oder privaten Android-APIs verwenden.

### 16.4 Zertifikats- und TrustManager-Prüfung

Ein selbstsigniertes Geräte-Zertifikat wird nicht über eine allgemeine öffentliche CA-Kette vertraut. Die spätere TrustManager-Implementierung muss stattdessen eng begrenzt prüfen:

- Zertifikat ist syntaktisch korrekt und zeitlich gültig.
- Zertifikat enthält den erwarteten EC-P-256-Public-Key.
- Die Zertifikatssignatur ist gültig; ungültig signierte Keystore-Standardzertifikate werden abgewiesen.
- Key Usage erlaubt digitale Signaturen; zusätzliche EKU-/Profilregeln werden vor der Implementierung festgelegt und auf API 29 praktisch geprüft.
- SHA-256-SPKI-Fingerprint stimmt exakt mit dem pro Kontakt freigegebenen Geräte-Fingerprint überein.
- Geräte-ID, Schlüsselversion und Kontaktfreigabe stimmen zusätzlich im PEERfect-Handshake überein.
- Unbekannte oder nicht freigegebene Schlüssel führen zum Abbruch. Kein Trust-all, keine stillen Ausnahmen und kein Downgrade.

### 16.5 Geplanter Machbarkeitstest – noch nicht ausgeführt

1. API-29-Referenzgerät bzw. API-29-Testsystem und mindestens ein neueres Android-Gerät.
2. EC-P-256-Schlüsselpaar im Android Keystore erzeugen; prüfen, dass `PrivateKey.getEncoded()` keinen exportierbaren Schlüssel liefert und die Signaturfunktion dennoch arbeitet.
3. Zertifikatskette, Selbstsignatur, Gültigkeit, Key Usage und SPKI-Fingerprint inspizieren.
4. Standard-`KeyManagerFactory` testen; Alias, Zertifikat und Keystore-Schlüssel im TLS-Handshake verwenden.
5. Falls der Standardpfad scheitert oder nicht kontrollierbar genug ist: denselben Test mit eigenem `X509ExtendedKeyManager` wiederholen.
6. Gegenseitige TLS-1.3-Authentisierung in beiden Rollen prüfen: A als Client/B als Server und umgekehrt.
7. Negativtests: falscher Pin, unbekanntes Zertifikat, abgelaufenes Zertifikat, fehlendes Client-Zertifikat, falsche Geräte-ID, widerrufener Schlüssel und TLS-1.2-only-Gegenstelle.
8. Auf mehreren Herstellern/Keystore-Sicherheitsstufen wiederholen; StrongBox nur als optionale zusätzliche Schutzstufe behandeln.

**Abnahmekriterien:** TLS 1.3 in beiden Rollen; gegenseitige Zertifikatsauthentisierung; exakt gepinnter SPKI-Schlüssel; erfolgreiche Signatur mit nicht exportierbarem Keystore-Schlüssel; kein Schlüsselmaterial außerhalb des Keystores; alle Negativtests brechen geschlossen ab.

**Status nach der Recherche:** Der reguläre Android-/Conscrypt-JSSE-Weg ist technisch plausibel und durch den Conscrypt-Quellcode als Integrationsmuster gestützt. Eine Freigabe für Implementierung ist noch nicht erteilt. Der API-29-Gerätetest und das konkrete Zertifikats-/TrustManager-Profil bleiben zwingend offen. Keine App-Implementierung, kein Prototyp, keine Builds, keine Tests und keine GitHub Actions wurden gestartet.


---

## 17. Vorschlag – PEERfect-Gerätezertifikat und Pinning-TrustManager

**Recherche- und Entwurfsstand: 14.12.2026.** Dies ist ein konkreter Sicherheitsvorschlag für den isolierten Machbarkeitstest, noch keine Implementierungsfreigabe. Die endgültige Kompatibilität der Zertifikatserweiterungen, KeyManager-Auswahl und TrustManager-Aufrufe muss auf Android 10/API 29 sowie weiteren Plattformen getestet werden.

### 17.1 Zertifikatsprofil – ein Zertifikat für beide TLS-Rollen

Ein Gerät verwendet dasselbe Geräteidentitätszertifikat für TLS-Client- und TLS-Serverauthentisierung. Das Zertifikat ist ein selbstsigniertes End-Entity-Zertifikat und keine CA.

| Feld / Erweiterung | Vorgeschlagener Wert |
|---|---|
| X.509-Version | v3 |
| Subject / Issuer | Identisch; neutraler, nicht personenbezogener Name, z. B. `CN=PEERfect Device` |
| Subject Public Key | EC, NIST P-256 / `secp256r1` |
| Certificate Signature | ECDSA mit SHA-256 |
| Serial Number | Kryptografisch zufällige positive 128-Bit-Zahl; niemals Standardwert 1; höchstens 20 Oktette |
| Basic Constraints | Kritisch, `CA=FALSE` |
| Key Usage | Kritisch, ausschließlich `digitalSignature` |
| Extended Key Usage | `id-kp-clientAuth` und `id-kp-serverAuth`; keine weiteren Zwecke und insbesondere kein `anyExtendedKeyUsage` |
| Subject Key Identifier | Aus dem öffentlichen Schlüssel abgeleitet |
| Authority Key Identifier | Auf denselben Geräteschlüssel bezogen, da selbstsigniert |
| Subject Alternative Name | Kein DNS-Name und keine IP-Adresse; PEERfect identifiziert den Peer ausschließlich über den bestätigten Schlüssel-Fingerprint, nicht über wechselnde Netzwerkadressen |
| Gültigkeit | Vorgeschlagene Obergrenze: 2 Jahre; `notBefore` mit begrenztem Vorlauf (z. B. 24 Stunden) gegen geringe Uhrabweichungen. Schlüsselrotation bleibt eine eigene Entscheidung. |

**Begründung:** TLS 1.3 verwendet bei diesem EC-Schlüssel digitale Signaturen. Der Schlüssel wird nicht für Zertifikatsausstellung, Schlüsseltransport, Datenverschlüsselung oder CA-Funktionen freigegeben. Da dasselbe Zertifikat in beiden Rollen eingesetzt wird, müssen beide EKU-Zwecke enthalten sein. RFC 5280 verlangt, dass Key Usage und EKU gemeinsam eingehalten werden; EKU darf die Verwendung nicht über die angegebenen Zwecke hinaus erweitern.

Der Zertifikatsname ist bewusst kein Nutzername und keine Kontaktadresse. Die Geräte-ID wird zusätzlich im geschützten PEERfect-Protokollhandshake geprüft und nicht aus Subject/CN abgeleitet. Der SPKI-Fingerprint ist der primäre kryptografische Identitätsanker.

### 17.2 Erzeugung und Ablage

- EC-P-256-Schlüsselpaar direkt im Android Keystore erzeugen.
- Private Key nur mit Signaturzweck und SHA-256-Digest verwenden; keine interaktive Authentisierung für jede TLS-Signatur, sofern die App-Hintergrundverbindung funktionieren soll. Diese bewusste Entscheidung wird im Bedrohungsmodell dokumentiert.
- Für die X.509-v3-Erweiterungen ist zu prüfen, ob das Android-generierte Zertifikat genügt. Falls nicht, wird ein geprüftes Zertifikatsbauwerkzeug verwendet, das nur die ASN.1-/X.509-Struktur erstellt und die Signatur über `Signature` mit dem nicht exportierbaren Keystore-`PrivateKey` ausführen lässt. Keine eigene Implementierung von ECDSA oder ASN.1.
- Das fertige öffentliche Zertifikat kann als Zertifikatskette dem vorhandenen Keystore-Key-Alias zugeordnet werden. Android dokumentiert den Austausch des Zertifikats; die konkrete Kombination mit einem nicht exportierbaren AndroidKeyStore-`PrivateKey` muss auf API 29 verifiziert werden. Es darf niemals ein neuer exportierbarer Schlüssel als Ersatz erzeugt werden.
- Nach dem Setzen der Kette erneut aus dem Keystore lesen und prüfen, dass der Public Key im Zertifikat exakt zum Public Key des ursprünglichen Schlüsselpaares passt und die private Schlüsselreferenz weiterhin dieselbe Keystore-Identität bezeichnet.

**Wichtige API-29-Prüfung:** Die öffentliche `KeyStore.setKeyEntry`-Signatur allein beweist nicht, dass jede AndroidKeyStore-Implementierung eine Zertifikatsketten-Ersetzung mit einem nicht exportierbaren PrivateKey unterstützt. Androids Plattformquellcode kennt einen Sonderpfad für bereits im Android Keystore liegende Schlüssel; das Verhalten muss dennoch auf API 29 und OEM-Geräten getestet werden. Falls die Ketten-Ersetzung scheitert, wird kein Schlüssel exportiert. Dann wird die TLS-KeyManager-Integration mit dem vom Android Keystore bereitgestellten Zertifikat neu bewertet; fehlende Erweiterungen dürfen nicht durch gelockerte Vertrauensregeln kompensiert werden.

### 17.3 TrustManager – ausschließlich kontaktgebundenes Pinning

Der TrustManager wird nicht als globaler Trust-all-Manager gebaut. Für jede geplante Peer-Verbindung wird eine eng begrenzte Prüfinstanz mit dem erwarteten Kontakt-/Geräte-Pin und dessen Freigabestatus gebunden. Ohne bekannten und freigegebenen Pin darf keine TLS-Verbindung als SecureSession gelten.

Für Serverzertifikate und Clientzertifikate gelten dieselben Zertifikatsregeln; die jeweiligen JSSE-Callbacks `checkServerTrusted` und `checkClientTrusted` werden beide streng implementiert.

Prüfreihenfolge:

1. Kette ist nicht null und enthält exakt ein Zertifikat (selbstsigniertes Geräte-Endzertifikat; keine unerwartete CA-Kette).
2. Zertifikat ist zeitlich gültig; eine nicht plausible Geräteuhr führt zu einem geschlossenen Fehler, nicht zum Überspringen der Gültigkeitsprüfung.
3. Subject und Issuer stimmen überein.
4. Zertifikatssignatur wird mit dem enthaltenen Public Key verifiziert.
5. Public Key ist EC auf NIST P-256 / `secp256r1`; Signaturalgorithmus entspricht ECDSA mit SHA-256.
6. Basic Constraints ist vorhanden und weist `CA=FALSE` aus.
7. Key Usage ist vorhanden und erlaubt `digitalSignature`; keine CA-/Schlüsseltransport-Verwendung.
8. EKU enthält genau die vorgesehenen TLS-Zwecke `clientAuth` und `serverAuth`; unbekannte oder zusätzliche Zwecke werden abgewiesen.
9. Keine unbekannte kritische Zertifikatserweiterung.
10. SHA-256 über die DER-kodierte SubjectPublicKeyInfo (SPKI) stimmt konstantzeitlich verglichen mit dem lokal gespeicherten Fingerprint des individuell freigegebenen Geräts überein.
11. Anschließend prüft der PEERfect-Handshake Geräte-ID, Schlüsselversion, Kontaktbezug und Freigabestatus. Erst danach wird SecureSession freigegeben.

Der Pin muss vor dem Handshake aus dem lokalen Kontakt-/Gerätespeicher stammen und an genau diesen erwarteten Peer gebunden sein. Ein vom Gegenüber während des Handshakes gelieferter Pin darf den gespeicherten Pin niemals ersetzen. Pin-Änderungen sind ein eigener Schlüsselwechsel- und Bestätigungsprozess.

### 17.4 JSSE-/TLS-Einstellungen und Fehlerverhalten

- TLS-Protokoll ausschließlich TLS 1.3.
- Serverseite verlangt Clientauthentisierung zwingend (`needClientAuth=true`); optionale Clientauthentisierung ist ausgeschlossen.
- Beide Seiten validieren das Peer-Zertifikat über denselben kontaktgebundenen Pin-Grundsatz.
- Keine öffentliche CA-Vertrauensliste als Ersatz für den Geräte-Pin; kein Trust-all und kein automatisches Akzeptieren selbstsignierter Zertifikate.
- Keine DNS-/IP-Hostname-Identität: PEERfect verwendet rohe direkte Peer-Verbindungen und authentisiert die Geräteidentität über SPKI-Pinning. Netzwerkadresse, Port und Subject/CN sind keine Identitätsbeweise.
- `getAcceptedIssuers()` und die Zertifikatsauswahl des Client-KeyManagers müssen gemeinsam getestet werden, damit die Clientseite ihr Gerätezertifikat bei TLS-1.3-mTLS tatsächlich präsentiert.
- `X509ExtendedTrustManager` kann Socket-/Engine-Kontext berücksichtigen; jede Überladung muss dieselben Pin-Prüfungen durchführen. Eine nicht implementierte Überladung darf nicht versehentlich auf eine permissive Standardimplementierung fallen.
- Fehler wie unbekannter Pin, Pin-Mismatch, Zertifikatsablauf, fehlerhafte Signatur, fehlende Clientauthentisierung, unzulässige Key Usage/EKU oder falsche Geräte-ID beenden den Handshake bzw. verhindern die Freigabe der SecureSession. Keine Ausweichroute.

### 17.5 Abnahmetests für Zertifikat und TrustManager

- Zertifikat mit gültiger Selbstsignatur, passender EKU und Key Usage wird bei korrektem Pin in Client- und Serverrolle akzeptiert.
- Zertifikat mit korrektem Pin, aber ungültiger Selbstsignatur wird abgewiesen.
- Zertifikat mit gültiger Signatur, aber falschem Pin wird abgewiesen.
- Falsche Kurve, falscher Signaturalgorithmus, CA=TRUE, fehlendes `digitalSignature`, fehlende clientAuth/serverAuth-EKU und zusätzliche unzulässige EKU werden abgewiesen.
- Abgelaufenes und noch nicht gültiges Zertifikat wird abgewiesen.
- Leere, mehrgliedrige oder unerwartete Zertifikatskette wird abgewiesen.
- Fehlendes Clientzertifikat wird vom Server abgewiesen.
- Richtiger Schlüssel mit falscher Geräte-ID oder Schlüsselversion wird vor Feature-Freigabe abgewiesen.
- Zertifikatsketten-Ersetzung im Android Keystore erhält den nicht exportierbaren Schlüssel und die Signaturfähigkeit; andernfalls wird der alternative sichere Weg geprüft, nicht die Schlüssel-Exportierung.
- Android 10/API 29 und mehrere neuere Android-/OEM-/TEE-/StrongBox-Konfigurationen.

**Status:** Zertifikatsprofil und TrustManager-Verhalten sind als konkreter Vorschlag spezifiziert. Noch keine endgültige Freigabe, kein Code, kein Prototyp und kein Geräte-/Emulatortest. Die zwei Jahre Zertifikatsgültigkeit sind ein Vorschlagswert und keine bereits festgelegte Schlüsselrotationsentscheidung.

### 17.6 Technische Referenzen

- Android Keystore / Zertifikat ersetzen: https://developer.android.com/privacy-and-security/keystore
- Android `KeyGenParameterSpec` und Bedingungen für gültige Selbstsignatur: https://developer.android.com/reference/android/security/keystore/KeyGenParameterSpec
- Android `KeyStore.setKeyEntry`: https://developer.android.com/reference/java/security/KeyStore#setKeyEntry(java.lang.String,java.security.Key,char[],java.security.cert.Certificate[])
- Android `X509TrustManager`: https://developer.android.com/reference/javax/net/ssl/X509TrustManager
- Android Warnung vor unsicheren TrustManager-Implementierungen: https://developer.android.com/privacy-and-security/risks/unsafe-trustmanager
- RFC 5280, insbesondere Key Usage, Extended Key Usage und Zertifikatsseriennummer: https://www.rfc-editor.org/rfc/rfc5280
- BSI TR-02103, TLS-Zertifikatsprofile: https://www.bsi.bund.de/SharedDocs/Downloads/DE/BSI/Publikationen/TechnischeRichtlinien/TR02103/BSI-TR-02103.pdf


## 18. Schlüsselrotation und Wiederherstellung – technischer Vorschlag

**Status dieses Abschnitts:** Recherche und Architekturvorschlag, noch keine verbindliche Produktfreigabe. Insbesondere Rotationsintervall, Bestätigungsablauf bei regulärer Rotation und Umfang eines möglichen Daten-Backups sind offen.

### 18.1 Drei Vorgänge strikt unterscheiden

PEERfect darf die folgenden Vorgänge nicht als denselben „Schlüsselwechsel“ behandeln:

1. **Zertifikatserneuerung bei unverändertem Geräteschlüssel:** Der SPKI-Fingerprint bleibt gleich. Das ist keine neue Geräteidentität und keine kryptografische Schlüsselrotation.
2. **Reguläre Rotation des Geräteschlüssels bei verfügbarer alter Schlüsselidentität:** Das bisherige Gerät kann den Wechsel noch mit dem bisher bestätigten Schlüssel nachweisen.
3. **Geräteverlust, Keystore-Verlust oder vermutete Kompromittierung:** Der bisherige private Schlüssel steht nicht mehr sicher zur Verfügung. Eine kryptografische Kontinuität kann dann nicht behauptet werden.

Die vorgeschlagene Zertifikatsgültigkeit von höchstens zwei Jahren aus Abschnitt 17 ist ausdrücklich nicht automatisch das Rotationsintervall des privaten Schlüssels.

### 18.2 Reguläre Rotation bei noch verfügbarem Altschlüssel

Vorgeschlagener Ablauf:

- Das Gerät erzeugt das neue EC-P-256-Schlüsselpaar direkt im Android Keystore. Der neue private Schlüssel bleibt nicht exportierbar.
- Die Geräte-ID bleibt bei einer Rotation derselben Geräteinstallation unverändert; die Schlüsselversion wird monoton erhöht.
- Eine kanonisch serialisierte Rotationsnachricht bindet mindestens Profil-ID, Geräte-ID, alte und neue Schlüsselversion, alten und neuen SPKI-Fingerprint, Protokollversion und einen eindeutigen Rotationsbezeichner.
- Der bisherige Geräteschlüssel signiert diese Rotationsnachricht. Der neue Schlüssel signiert zusätzlich einen Proof-of-Possession über denselben Rotationsbezeichner.
- Kontakte prüfen die Signatur mit dem bisher lokal bestätigten Schlüssel, die neue Signatur mit dem neuen öffentlichen Schlüssel, die exakte Geräte-ID sowie die strikt höhere Schlüsselversion.
- Ein Kontakt darf einen neuen Pin erst nach erfolgreicher Prüfung und dem vorgesehenen Bestätigungsablauf speichern. Der alte Schlüssel bleibt bis zum bestätigten Übergang als historischer Verifikationsschlüssel gespeichert, wird danach aber nicht mehr für neue Sessions zugelassen.
- Ein Versionsrücksprung, doppelte Rotations-ID, nicht passender Gerätebezug oder ungültige Signatur führt zu Abbruch und Sicherheitswarnung.

**Offene Sicherheitsentscheidung:** Eine Signatur des alten Schlüssels beweist Kontinuität nur unter der Annahme, dass der alte Schlüssel nicht kompromittiert ist. Bei vermuteter Kompromittierung darf eine damit signierte Rotation nicht als sicherer Beweis gelten. Es muss festgelegt werden, ob reguläre Rotationen von jedem Kontakt ausdrücklich bestätigt werden oder ob ein enger, zuvor festgelegter Kontinuitätsablauf genügt. Dieser Abschnitt entscheidet das noch nicht.

### 18.3 Verlust, Zurücksetzen oder Kompromittierung eines Geräts

- Ein Ersatzgerät erzeugt eine neue Geräte-ID und ein vollständig neues Schlüsselpaar im eigenen Android Keystore.
- Der Ersatz erhält keinerlei automatische Vertrauensstellung durch Profilnamen, Google-Konto, App-Backup, QR-Link, ein anderes Gerät oder eine alte Geräte-ID.
- Jeder bestehende Kontakt muss das Ersatzgerät einzeln und ausdrücklich freigeben. Dies entspricht der bereits verbindlichen Mehrgeräteentscheidung.
- Wenn der alte Schlüssel nicht verfügbar ist, wird keine alte-zu-neue Schlüsselkontinuität behauptet.
- Bei Kompromittierungsverdacht wird das alte Gerät lokal gesperrt, soweit noch möglich. Widerrufe werden signiert und bei der nächsten direkten Verbindung verteilt. Offline-Kontakte können den Widerruf mangels Infrastruktur erst später erhalten; eine sofortige globale Sperre wird nicht versprochen.
- Ein verlorenes Gerät bleibt bis zur Kenntnis des Widerrufs durch einen entfernten Kontakt technisch möglicherweise noch authentisierbar. Diese dezentrale Grenze muss in der Sicherheitsanzeige verständlich bleiben.

### 18.4 Android Keystore, Backup und Wiederherstellung

Android Auto Backup kann standardmäßig einen großen Teil der App-Daten sichern. Sicherungsregeln müssen deshalb bewusst und getrennt für Cloud-Backup und direkte Geräteübertragung definiert werden. Ein deaktiviertes `android:allowBackup` allein ist auf Android 12+ nicht auf allen Herstellern ein verlässlicher Ausschluss sämtlicher Geräte-zu-Geräte-Übertragungen.

Vorgeschlagene Sicherheitsregeln:

- Private Android-Keystore-Schlüssel werden niemals als App-Datei exportiert oder als portables Backup behandelt.
- Eine wiederhergestellte Datenbank, Geräte-ID, Zertifikatsdatei oder Konfigurationsdatei beweist nicht, dass der dazugehörige private Keystore-Schlüssel auf dem Zielgerät vorhanden ist.
- Nach Restore muss die App den Keystore-Alias laden und eine echte Signatur-Probe mit dem erwarteten öffentlichen Schlüssel durchführen. Fehlt der Schlüssel, ist er ungültig oder passt der Public Key nicht, wird die alte Geräteidentität gesperrt und die Installation als neues Gerät behandelt.
- Gerätegebundene Chiffrate, lokale Tokens und kryptografische Zustände, die ohne den ursprünglichen Keystore-Schlüssel nicht mehr nutzbar sind, dürfen nicht unbesehen wiederhergestellt und als gültig markiert werden.
- Backup-Regeln müssen Cloud-Backup und Device-to-Device-Transfer separat prüfen; keine Wiederherstellung darf Kontaktfreigaben oder Gerätevertrauen auf ein neues Schlüsselpaar übertragen.
- Ein optionales Datenarchiv für Nutzerinhalte wäre ein eigener, später zu entscheidender Vorgang. Es darf keine Geräteidentität, keinen TLS-Privatschlüssel und keine globale Vertrauenswurzel enthalten und darf die Einzelbestätigung jedes Kontakts nicht umgehen.

Android dokumentiert sowohl die Steuerung von Auto-Backup-Inhalten als auch die getrennten Regeln für Cloud- und Geräteübertragung. Die genaue PEERfect-Backup-Policy und das Restore-Verhalten müssen auf API 29 und aktuellen Android-Versionen sowie auf mehreren OEM-Geräten getestet werden.

### 18.5 Lokale Schlüssel- und Zustandsfehler

Folgende Fälle müssen getrennt erkannt und fail-closed behandelt werden:

- Keystore-Alias fehlt nach Neuinstallation/Restore.
- Private-Key-Operation schlägt fehl oder der Schlüssel wurde dauerhaft invalidiert.
- Zertifikat und Keystore-Public-Key passen nicht zusammen.
- Schlüsselversion oder gespeicherter SPKI-Fingerprint stimmen nicht überein.
- App-Daten wurden zurückgespielt, während der zugehörige Geräteschlüssel fehlt.
- Gerät wurde ersetzt oder auf Werkseinstellungen zurückgesetzt.

In keinem dieser Fälle darf PEERfect stillschweigend einen neuen Schlüssel unter alter Geräteidentität erzeugen oder den alten Pin überschreiben. Stattdessen: SecureSession blockieren, verständlichen Wiederherstellungsstatus anzeigen, neue Geräteidentität erzeugen und die erneute Einzelbestätigung durch Kontakte verlangen.

### 18.6 Noch zu entscheidende Produktfragen

1. Welches Ereignis löst eine reguläre Geräteschlüsselrotation aus: feste Cryptoperiod, Sicherheitsereignis oder beides?
2. Muss jeder Kontakt eine reguläre, durch den alten Schlüssel signierte Rotation ausdrücklich bestätigen?
3. Soll PEERfect nur Geräteeinstellungen und ungefährliche Metadaten sichern oder später auch ein separat verschlüsseltes Nutzer-Datenarchiv anbieten?
4. Wie lange bleiben alte öffentliche Schlüssel und signierte Rotationsnachweise für die Prüfung historischer Nachrichten erhalten?
5. Wie wird der Nutzer vor einem Gerätewechsel auf noch nicht synchronisierte lokale Daten hingewiesen?

### 18.7 Offizielle technische Referenzen

- Android Keystore: Schlüsselmaterial, Keystore-Schlüsselerzeugung und Zertifikatsverwaltung: https://developer.android.com/privacy-and-security/keystore
- Android Auto Backup: Standardumfang, Backup-Regeln und getrennte Cloud-/Device-Transfer-Regeln: https://developer.android.com/identity/data/autobackup
- Android KeyGenParameterSpec: dauerhafte Invalidierung bei bestimmten Authentisierungs-/Sperrbildschirmänderungen: https://developer.android.com/reference/android/security/keystore/KeyGenParameterSpec.Builder
- Android KeyStore.setKeyEntry: Verhalten beim Ersetzen eines vorhandenen Alias: https://developer.android.com/reference/java/security/KeyStore#setKeyEntry(java.lang.String,java.security.Key,char[],java.security.cert.Certificate[])
- Android Backup-Sicherheitsbest Practices: https://developer.android.com/privacy-and-security/risks/backup-best-practices

**Status:** Schlüsselrotation und Recovery technisch voruntersucht und als Vorschlag festgehalten. Noch keine verbindliche Entscheidung zum Rotationsintervall, zur Kontaktbestätigung regulärer Rotationen oder zu Nutzer-Datenarchiven. Keine App-Implementierung, kein Prototyp, keine Builds, keine Tests und keine GitHub Actions.


## 19. Profil-Recovery-Schlüssel und Smartphone-Wechsel – verbindliche Produktentscheidung

**Entscheidung:** PEERfect erhält einen separaten, vom Nutzer offline aufzubewahrenden Profil-Recovery-Schlüssel. Es gilt ausdrücklich Variante A: Der Recovery-Schlüssel weist die Kontinuität der Profilidentität nach, ersetzt aber niemals die individuelle Annahme durch jeden bestehenden Kontakt.

### Ersteinrichtung
- Bei der ersten Einrichtung wird zusätzlich zur Geräteidentität eine separate Profil-Recovery-Autorität erzeugt.
- Der Recovery-Schlüssel ist kryptografisch zufällig und ausreichend stark; er wird nicht aus einem frei gewählten, möglicherweise schwachen Passwort abgeleitet.
- PEERfect stellt ihn in einer sicher speicherbaren Wiederherstellungsform mit Integritäts-/Prüfmerkmal bereit. Der Nutzer wird ausdrücklich aufgefordert, ihn offline und getrennt vom Smartphone aufzubewahren.
- Der Recovery-Privatschlüssel wird weder an einen PEERfect-Server noch an Kontakte oder Cloud-Dienste übertragen und gehört nicht in Android Auto Backup.
- Kontakte speichern beim ursprünglichen, bestätigten Kontaktaufbau den öffentlichen Profil-Recovery-Vertrauensanker zusammen mit der bestätigten Profilidentität. Der private Recovery-Schlüssel bleibt geheim.
- Der Recovery-Schlüssel ist weder TLS-Geräteschlüssel noch TSL1-Lizenzschlüssel noch APK-Signaturschlüssel.

### Smartphone-Wechsel
1. Auf dem neuen Smartphone wählt der Nutzer „Vorhandene Identität wiederherstellen“ und gibt den gespeicherten Recovery-Schlüssel ein bzw. importiert ihn.
2. Das neue Smartphone erzeugt eine neue Geräte-ID und ein eigenes, nicht exportierbares Geräteschlüsselpaar im Android Keystore. Der alte private Geräteschlüssel wird nicht kopiert.
3. Das neue Gerät beweist mit einer kryptografischen Signatur über eine frische, kontextgebundene Challenge den Besitz der Profil-Recovery-Autorität.
4. Über einen bereits bekannten direkten Kontaktweg wird jedem bisherigen Kontakt eine Gerätewechsel-Anfrage übermittelt. Der Recovery-Nachweis zeigt, dass die Anfrage zur zuvor bestätigten Profilidentität gehört.
5. Jeder Kontakt entscheidet separat und ausdrücklich. Vor seiner Annahme gibt es für diesen Kontakt keine SecureSession und keinen Zugriff auf Chats, Gruppen, Anrufe oder Dateien.
6. Nach Annahme wird die neue Geräte-ID samt vollständigem Geräteschlüssel-Fingerprint an genau diesen Kontakt gebunden. Die Annahme wird lokal protokolliert und bei nächster direkter Verbindung synchronisiert.

### Vorgesehene Kontaktmeldung
**„[Anzeigename] hat sein Smartphone gewechselt und möchte wieder mit dir verbunden werden.“**

Aktionen:
- **„Benutzer wieder annehmen“**
- **„Ablehnen“**

Die Oberfläche darf ergänzend kenntlich machen: „Profil-Recovery erfolgreich verifiziert“. Das ist ein Identitätskontinuitätsnachweis, keine automatische Kontaktfreigabe. Die Meldung darf keine Annahme suggerieren, die bereits erfolgt wäre.

### Sicherheits- und Fehlerregeln
- Recovery-Schlüssel allein schaltet keinen Kontakt frei und gewährt keinen Zugriff auf Kontaktinhalte.
- Jede Anfrage bindet mindestens Profilkennung, neue Geräte-ID, neuen SPKI-Fingerprint, Schlüsselversion, Challenge/Nonce, Anfrage-ID und Protokollkontext. Wiederverwendung oder Replay einer alten Anfrage wird abgewiesen.
- Recovery-Material wird niemals als Geräteschlüssel wiederverwendet oder in eine TLS-Sitzungsschlüsselableitung eingebaut.
- Ein kompromittierter Recovery-Schlüssel kann falsche Gerätewechsel-Anfragen mit gültigem Profilkontinuitätsnachweis ermöglichen. Deshalb muss die UI die neue Geräteidentität sichtbar machen und die individuelle Kontaktentscheidung erhalten bleiben. Ein Verfahren zur Erneuerung/Widerrufung des Recovery-Vertrauensankers ist gesondert festzulegen.
- Ohne Recovery-Schlüssel und ohne noch verfügbares vertrauenswürdiges Altgerät kann die alte Profilidentität nicht sicher wiederhergestellt werden. Dann muss eine neue Profilidentität erstellt und bei Kontakten neu bestätigt werden.
- Ein Recovery-Schlüssel stellt keine verlorenen lokalen Chat-/Dateidaten wieder her. Datenmigration/Backup bleibt ein getrenntes Konzept.
- Es gibt weiterhin keinen zentralen Server, keine zentrale Kontaktliste, keine Signalisierung, keinen STUN/TURN-/Relay- oder Cloud-Fallback. Die Anfrage kann nur über einen verfügbaren direkten Kontaktweg zugestellt werden; andernfalls bleibt sie lokal ausstehend.

### Noch zu spezifizieren
- Konkretes Recovery-Schlüsselformat und geprüfte Standardkodierung inklusive Prüfsumme.
- Erzeugungs-, Anzeige-, Bestätigungs- und sichere Import-/Eingaberoutine.
- Rotation und Widerruf des Profil-Recovery-Vertrauensankers, insbesondere bei Verlust oder Kompromittierung.
- Umgang mit parallelen Gerätewechsel-Anfragen und bereits angenommenen/abgelehnten Anfragen.
- Ob und wie ein optionales verschlüsseltes Nutzerdatenarchiv unabhängig vom Recovery-Schlüssel angeboten wird.

**Status:** Variante A und die individuelle Kontaktannahme sind verbindlich entschieden. Die konkrete Kryptografie-/Formatwahl und Implementierung bleiben offen. Keine Implementierung freigegeben.


## 20. Recovery-Datei: Speicherort, Dateiformat und Nutzerablauf

**Verbindliche Produktentscheidung:** Der Nutzer darf die verschlüsselte Profil-Recovery-Datei direkt im lokalen Handyspeicher ablegen und später selbst auf ein weiteres sicheres Medium kopieren.

### Dateiname und standardisiertes Containerformat
- Vorgeschlagener Standarddateiname: `PEERfect_Recovery.pfr`.
- Die Endung `.pfr` kennzeichnet ein PEERfect-Recovery-Artefakt; sie ist keine eigene kryptografische Formatdefinition.
- **Container:** CMS `AuthEnvelopedData` nach RFC 5083, mit AES-GCM nach RFC 5084. Der verschlüsselte Inhalt enthält den DER-kodierten PKCS#8-`PrivateKeyInfo`-Datensatz und die minimalen Profilmetadaten gemäß [Recovery-Spezifikation](ARCHITEKTUR_RECOVERY_ROTATION_UND_BACKUP.md).
- **Passwortempfänger:** CMS `PasswordRecipientInfo` nach RFC 3211 mit PBKDF2-HMAC-SHA-256. Der zufällige Content-Encryption-Key wird mit `id-alg-PWRI-KEK` nach RFC 3211, Abschnitt 2.3, und AES-256-CBC als innerem Wrap-Algorithmus geschützt. Die ursprüngliche Kombination mit RFC 3394 war nicht das passende PWRI-Profil.
- Damit stammen Container, Passwortempfänger, Schlüsselableitung, Schlüssel-Wrapping und authentisierte Inhaltsverschlüsselung aus veröffentlichten Standards. Keine selbst entwickelte Kryptografie und kein selbst erfundener Verschlüsselungscontainer.

### Festgelegtes kryptografisches Profil – Recovery-Datei Version 1
- PBKDF2: HMAC-SHA-256, **600.000 Iterationen**, Salt **16 Byte**, abgeleiteter KEK **32 Byte**.
- Passwortempfänger: RFC 3211 PWRI-KEK mit AES-256-CBC und einem frischen 16-Byte-IV für das standardisierte Key-Wrapping; die Inhaltsverschlüsselung bleibt AES-256-GCM.
- Content-Encryption-Key: kryptografisch zufällig, **32 Byte und pro Export neu**.
- Inhaltsverschlüsselung: **AES-256-GCM**, Nonce **12 Byte**, Authentisierungstag **16 Byte**.
- Alle Zufallswerte werden mit einem kryptografisch sicheren Zufallszahlengenerator erzeugt. Schlüssel/Nonce-Paare dürfen niemals wiederverwendet werden.
- Kennwort wird als Unicode-NFC normalisiert und UTF-8-kodiert; keine stille Leerzeichenentfernung oder sonstige überraschende Kennwortänderung.
- Kennwort-Mindestlänge: **16 Unicode-Zeichen**. Empfehlung: ein Passwortmanager-generiertes Kennwort mit mindestens 20 Zeichen oder mindestens fünf zufällige Wörter. PEERfect zeigt eine Kennwortstärke-/Bestätigungshilfe, speichert das Kennwort aber nicht.
- Parser akzeptiert keine schwächeren KDF-/Cipher-Profile, keine unbekannten Algorithmen und keine stillen Downgrades. Für Iterationswerte gelten sichere Unter- und Obergrenzen, damit manipulierte Parameter weder die Sicherheit absenken noch unbeschränkte Rechenlast auslösen.
- Version 1 verwendet keine Argon2id-Erweiterung innerhalb dieses CMS-Profils. PBKDF2 wird hier bewusst gewählt, weil es als KDF für CMS PasswordRecipientInfo standardisiert ist und die standardisierte PWRI-KEK-Kombination ermöglicht. Eine spätere Änderung erfordert eine neue explizite Formatversion und Kompatibilitätsprüfung.

### Ablage auf dem Smartphone
- PEERfect bietet beim Erstellen/Exportieren einen bewussten Speicherdialog an und schlägt den lokalen Gerätespeicher vor (z. B. Dokumente oder Downloads).
- Der Nutzer kann die Datei dort speichern und anschließend manuell auf USB-Stick, einen anderen Datenträger oder ein anderes selbst kontrolliertes Offline-Medium kopieren.
- Die Recovery-Datei darf nicht als Klartext im App-Verzeichnis oder in einem temporären Export liegen bleiben.
- PEERfect lädt die Datei nicht selbst zu Cloud-Diensten hoch und nimmt sie nicht in das automatische Android-App-Backup auf. Die konkrete Backup-/Transfer-Ausschlussstrategie muss für die unterstützten Android-Versionen und OEMs geprüft werden.
- Wenn der Nutzer im Speicherdialog bewusst einen Cloud- oder synchronisierten Speicheranbieter auswählt, muss PEERfect dies klar kenntlich machen; empfohlen bleibt eine lokale/offline Ablage.
- Das separate Kennwort darf weder im Dateinamen noch in derselben Datei oder einem automatischen Backup abgelegt werden.

### Schutz und erfolgreicher Export
- Das Recovery-Kennwort wird separat vom Nutzer festgelegt und muss ausreichend stark sein. PEERfect darf es nicht zusammen mit der Recovery-Datei speichern.
- AES-GCM-Authentisierung muss vor Freigabe irgendwelcher entschlüsselten Daten erfolgreich geprüft werden. Bei falschem Kennwort, Manipulation, beschädigtem Container oder ungültigen Parametern wird die Datei vollständig abgewiesen; keine Teilverarbeitung und keine aussagekräftigen Detailfehler, die Offline-Angriffe erleichtern.
- Danach prüft PEERfect die DER-Struktur und den Schlüsseltyp (separater EC-P-256-Profil-Recovery-Schlüssel), leitet den öffentlichen Schlüssel ab und prüft den enthaltenen SPKI. Beim Export muss er zusätzlich dem lokal erwarteten, bereits bekannten öffentlichen Schlüssel entsprechen. Auf einem neuen Gerät ohne alte Zustandsdaten kann nur der Kontakt seinen unabhängig gespeicherten Vertrauensanker prüfen.
- Zusätzlich wird eine frische, kontextgebundene Signaturprobe verlangt. Der Export gilt erst als erfolgreich, wenn PEERfect die gespeicherte Datei erneut einliest, authentisiert entschlüsselt und den enthaltenen Schlüssel gegen den erwarteten öffentlichen Vertrauensanker prüft.
- Nach erfolgreicher Prüfung zeigt PEERfect den Speicherort/Dateinamen und eine klare Aufforderung, eine zweite Kopie auf einem getrennten Medium anzulegen.
- Temporäre Klartext-Schlüsselkopien werden nur so kurz wie technisch erforderlich im Arbeitsspeicher gehalten und anschließend bestmöglich entfernt; dies ist keine Garantie gegen Speicherabbilder oder kompromittierte Geräte.

### Wiederherstellung auf einem neuen Smartphone
1. Nutzer wählt „Vorhandene Identität wiederherstellen“.
2. Er wählt die Datei `PEERfect_Recovery.pfr` aus und gibt das separate Kennwort ein.
3. PEERfect prüft zunächst Formatversion und begrenzte Parameterwerte, authentisiert und entschlüsselt den CMS-Container und prüft den enthaltenen PKCS#8-Schlüssel.
4. Die Datei enthält Profil-ID, Recovery-Schlüsselversion und SPKI. Lokaler Import prüft die Konsistenz und den Schlüsselbesitz; jeder bisherige Kontakt prüft den Nachweis gegen seinen eigenen unabhängig gepinnten Recovery-Vertrauensanker. Ohne bekannte Kontaktdaten muss der direkte Kontaktweg zunächst neu hergestellt werden; kein serverseitiges Verzeichnis.
5. Das neue Gerät erzeugt eine neue Geräte-ID und ein neues nicht exportierbares Android-Keystore-Geräteschlüsselpaar.
6. Das neue Gerät beweist mit dem Recovery-Schlüssel die Profilkontinuität; der private Recovery-Schlüssel wird nur vorübergehend für diesen Nachweis geladen.
7. Jeder bestehende Kontakt erhält über den bekannten direkten Kontaktweg eine Anfrage und muss das neue Gerät einzeln annehmen oder ablehnen.
8. Erst nach individueller Annahme wird die neue Geräte-ID samt vollständigem SPKI-Fingerprint an diesen Kontakt gebunden.

**Sicherheitsgrenzen und Hinweise:**
- Eine Recovery-Datei, die ausschließlich auf dem verlorenen Smartphone liegt, hilft bei Verlust oder Defekt dieses Smartphones nicht. PEERfect muss deshalb ausdrücklich zur zweiten Kopie auf einem getrennten Medium auffordern.
- Bei Verlust der Datei oder Vergessen des Kennworts und gleichzeitigem Verlust aller vertrauenswürdigen Altgeräte ist die alte Profilidentität nicht sicher wiederherstellbar.
- Die Recovery-Datei stellt keine lokalen Chats, Gruppeninhalte oder Dateien wieder her; Datenmigration/Archiv bleibt ein separater Vorgang.
- Besitz der Recovery-Datei allein schaltet keinen Kontakt frei und gewährt keinen Zugriff auf Kontaktinhalte.
- Die Endung `.pfr` ist kein Sicherheitsmerkmal; Sicherheit entsteht durch den standardisierten CMS-Container, die authentisierte AES-GCM-Verschlüsselung, die Passwortableitung, den Public-Key-Abgleich und das fortbestehende Einzelannahme-Verfahren.

### Technische Freigabebedingungen vor Implementierung
- Die konkrete CMS-/ASN.1-Implementierung muss aus einer gepflegten, geprüften Kryptografiebibliothek stammen; keine Eigenimplementierung von CMS, PBKDF2, AES-GCM oder PWRI-KEK.
- Kompatibilität und Interoperabilität sind auf Android API 29 sowie aktuellen Android-Versionen praktisch nachzuweisen. Android stellt `EncryptedPrivateKeyInfo` bereit; daraus folgt jedoch keine Garantie, dass das vollständige CMS-Profil auf jedem Provider ohne zusätzliche Bibliothek verfügbar ist.
- Negativtests müssen falsches Kennwort, manipulierten Ciphertext, veränderten Authentisierungstag, ungültige ASN.1-/CMS-Strukturen, unbekannte Algorithmen, zu niedrige/zu hohe Iterationswerte und falschen Recovery-Public-Key abdecken.
- Export/Import muss auf mindestens zwei getrennten Geräten erfolgreich getestet werden, einschließlich Prüfung, dass kein privater Recovery-Schlüssel dauerhaft im Klartext gespeichert wird.
- Bis diese Nachweise vorliegen, ist das Profil eine verbindliche Architekturvorgabe, aber keine Behauptung bereits nachgewiesener Android-Kompatibilität.

**Referenzstandards und Leitlinien:** RFC 3211 (CMS PasswordRecipientInfo und PWRI-KEK), RFC 5652 (CMS), RFC 5083 (CMS AuthEnvelopedData), RFC 5084 (AES-GCM in CMS), RFC 8018 (PBKDF2) sowie OWASP Password Storage Cheat Sheet (PBKDF2-HMAC-SHA-256 Work-Factor-Leitwert).

**Weiterhin offen:** konkrete Bibliothekswahl und API-29-/OEM-Interoperabilitätsnachweis, Kennwort-UX, sichere Dateiauswahl-/Export-API, Ausschluss von App-Backup und Geräteübertragung, Recovery-Key-Rotation/Widerruf sowie praktische Sicherheits- und Negativtests.


## 21. Recovery: Rotation, Bibliothek, Backup und erneute Kontaktannahme (26.12.2026)

Der konkrete konsolidierte Entwurf liegt in [ARCHITEKTUR_RECOVERY_ROTATION_UND_BACKUP.md](ARCHITEKTUR_RECOVERY_ROTATION_UND_BACKUP.md). Er schließt die bisherigen offenen Konzeptfragen zu Recovery-Rotation, kompromittierten Schlüsseln, Dateimetadaten, direktem Erstkontakt nach Totalverlust, Kennwort-/Speicher-UX und Backup-Ausschlüssen. Die Korrektur des PWRI-KEK-Algorithmus in Abschnitt 20 folgt dem Standard und der geprüften Bouncy-Castle-API; kein Sicherheits-Downgrade der AES-GCM-Inhaltsverschlüsselung. Der Entwurf bleibt bis zu Review und praktischen Nachweisen ohne Implementierungsfreigabe. Frühere unverbindliche Aussagen in Abschnitten 13/15/18 werden durch die späteren Produktentscheidungen und diesen Entwurf konkretisiert.
