# PEERfect – Technische Architektur für direkte Status-Pings

**Stand:** 14.12.2026  
**Status:** Architekturentwurf zur Prüfung; keine Implementierung und kein Praxistest.  
**Arbeitsbranch:** `development`

## 1. Ziel und feste Grenzen

Der PEERfect-Ping soll einen bestätigten Kontakt direkt erreichen und – wenn das Zielgerät antworten kann – dessen freigegebenen Präsenzstatus liefern.

Verbindlich:
- Ausschließlich direkte App-zu-App-Kommunikation.
- Kein zentraler PEERfect-Server, kein Verzeichnis, kein Rendezvous, keine Signalisierung über Dritte.
- Kein STUN, TURN, Relay, Cloudspeicher oder zentrale Warteschlange.
- Keine automatische Offline-Anzeige. Die einzigen Präsenzwerte sind **Online**, **Beschäftigt** und **Unbekannt**.
- Ein Timeout oder fehlender Netzwerkpfad bedeutet ausschließlich **Unbekannt**.
- „Als Offline anzeigen“ ist nur eine lokale Privatsphäre-Einstellung; Kontakte sehen ausschließlich **Unbekannt**.

Diese Architektur kann keine globale Erreichbarkeit über beliebige Internetnetze garantieren.

## 2. Schichtenmodell

### A. Kontaktidentität
Jede Installation erhält eine interne Geräteidentität und ein kryptografisches Schlüsselpaar. Der öffentliche Schlüssel wird beim bestätigten Kontaktaufbau über QR-Code, persönlichen Einladungslink oder lokale Geräteerkennung ausgetauscht und durch die Annahme des Kontakts gebunden.

- Private Schlüssel bleiben im Android Keystore bzw. in einer dafür geeigneten sicheren Schlüsselverwaltung.
- Geräte-/Kontakt-Fingerprints müssen sichtbar vergleichbar und bei unerwartetem Schlüsselwechsel warnfähig sein.
- Ein neuer Geräteschlüssel darf nicht stillschweigend den zuvor bestätigten Schlüssel ersetzen.
- Mehrere Geräte pro Nutzer und Wiederherstellung sind gesondert zu planen.

### B. Direkte Gerätefindung
Es gibt keinen universellen Suchdienst. PEERfect verwendet nur direkte Wege, die tatsächlich verfügbar sind:

1. **Gleiches lokales WLAN:** NSD/DNS-SD/mDNS kann PEERfect-Dienste im lokalen Netz entdecken. Anschließend wird die vom System aufgelöste lokale Adresse verwendet.
2. **Bluetooth/Nähe:** Gesonderter lokaler Discovery- und Verbindungsweg, wenn beide Nutzer die nötigen Berechtigungen erteilen.
3. **Internet:** Nur bei einem bereits bekannten, aktuellen und direkt erreichbaren Endpunkt, beispielsweise einer passenden globalen IPv6-Route oder einer bewusst eingerichteten Portweiterleitung.
4. **Einladung/QR:** Übermittelt beim Austausch Identitäts- und gegebenenfalls momentane Verbindungsdaten. Sie aktualisiert diese Daten später nicht automatisch.

IP-Adressen und Ports sind flüchtige Verbindungsdaten, keine dauerhafte Geräteidentität. Nach Netzwechsel muss PEERfect alte Endpunkte verwerfen bzw. als veraltet markieren. Ohne neuen direkten Austausch oder einen anderen direkten Discovery-Weg kann die Verbindung dann unbekannt bleiben.

### C. Sicherer Transport
Vor jedem Status-Ping muss ein direkter, verschlüsselter Kanal mit der bestätigten Geräteidentität aufgebaut werden.

Prüfrichtung:
- TLS 1.3 mit gegenseitiger Geräteauthentisierung und fest an den bestätigten PEERfect-Geräteschlüssel gebundener Vertrauensprüfung ist ein Kandidat.
- Die konkrete Android-Bibliothek, Zertifikats-/Schlüsselabbildung und Kompatibilität sind vor Implementierung zu prüfen.
- Keine selbst entwickelte Verschlüsselung oder selbst erfundene Kryptografie.
- Eine erfolgreiche Transportverschlüsselung allein reicht nicht: Die App muss weiterhin prüfen, dass der Gegenpart zum bestätigten Kontakt/Gerät gehört.

**Noch keine endgültige Bibliotheks- oder Protokollfreigabe.**

## 3. Ping-Ablauf

1. **Erreichbarkeitsweg auswählen:** PEERfect verwendet nur einen bekannten, aktuellen direkten Endpunkt oder lokale Discovery.
2. **Direktkanal aufbauen:** Verbindung wird verschlüsselt und die Geräteidentität gegenseitig geprüft.
3. **Ping-Anfrage senden:** Die Anfrage enthält mindestens Protokollversion, zufällige Anfragekennung/Nonce, Zielgerätekennung und eine kurze Gültigkeitsgrenze.
4. **Anfrage prüfen:** Das Zielgerät prüft Kontaktfreigabe, Geräteidentität, Gültigkeit und ob die Anfrage bereits verarbeitet wurde.
5. **Status bestimmen:** Das Zielgerät liest seinen aktuellen freigegebenen Präsenzstatus.
6. **Antwort senden:** Die Antwort enthält dieselbe Anfragekennung/Nonce, Zielgerätekennung, Antwortzeitpunkt und genau einen erlaubten Statuswert.
7. **Antwort prüfen:** Der Absender prüft Geräteidentität, Authentizität, Nonce-Übereinstimmung, Frische und Gültigkeit.
8. **UI aktualisieren:** Nur eine gültige frische Antwort darf Online oder Beschäftigt anzeigen. Alle anderen Fälle bleiben Unbekannt.

### Zulässige Statusantworten

| Antwortwert | Bedeutung |
|---|---|
| `ONLINE` | Zielgerät bestätigt ausdrücklich Online und gibt diesen Status frei. |
| `BUSY` | Zielgerät bestätigt ausdrücklich Beschäftigt. |
| `UNKNOWN` | Zielgerät verbirgt den Präsenzstatus oder kann keine verlässliche Statusaussage freigeben. |

Es gibt keinen `OFFLINE`-Wert im Protokoll.

**„Als Offline anzeigen“:** Das Zielgerät antwortet bei einer gültigen Anfrage ausdrücklich mit `UNKNOWN`. Es darf nicht versehentlich Online, Beschäftigt, Zuletzt-online oder indirekte Aktivitätshinweise offenlegen.

**Keine Antwort:** Es existiert keine Statusantwort. Die Kontaktanzeige bleibt `UNKNOWN`. Der Grund kann Netzwerk, NAT/CGNAT, Firewall, veralteter Endpunkt, Energiesparen, App-Beendigung oder ein ausgeschaltetes Gerät sein; PEERfect behauptet keinen bestimmten Grund, wenn er nicht belegt ist.

## 4. Schutz gegen alte oder gefälschte Antworten

- Jede Anfrage erhält eine kryptografisch sichere, zufällige Nonce bzw. eindeutige Anfragekennung.
- Die Antwort muss genau diese Kennung zurückgeben.
- Antwort muss an die bestätigte Geräteidentität und den geschützten Kanal gebunden sein.
- Alte, verspätete, doppelte oder für eine andere Anfrage bestimmte Antworten werden verworfen.
- Statusantworten haben eine kurze Gültigkeitsdauer; nach Ablauf wird die Anzeige wieder Unbekannt.
- Wiederholte Anfragen werden begrenzt, damit kein unnötiger Akku-/Datenverbrauch oder Ping-Sturm entsteht.
- Fehlerhafte Signatur, falsche Identität oder Replay-Verdacht erzeugen eine Sicherheitswarnung bzw. Diagnose, aber niemals Online oder Beschäftigt.

Nonce, Frischeprüfung und Identitätsbindung sind Anforderungen. Das konkrete Nachrichtenformat und die Umsetzung werden mit einer geprüften Bibliothek bzw. einem etablierten Protokoll festgelegt, nicht selbst kryptografisch erfunden.

## 5. Status- und Zeitmodell

- **Online/Beschäftigt:** Nur solange ein frischer, gültiger Ping-Nachweis vorliegt.
- **Unbekannt:** Standardzustand bei App-Start, abgelaufenem Nachweis, Timeout, fehlendem Endpunkt, Netzwechsel, ungültiger Antwort, Hintergrundbeschränkung oder aktivierter Statusverborgenheit.
- Es wird kein „Zuletzt offline“-Zeitpunkt geführt oder angezeigt.
- Ein optionaler Zeitpunkt „Zuletzt erfolgreich direkt bestätigt“ darf nur nach gesonderter Datenschutzentscheidung angezeigt werden; bei „Als Offline anzeigen“ ist er vollständig zu unterdrücken.
- Nutzer können ein gewünschtes Prüfintervall wählen. Android kann die tatsächliche Ausführung verzögern; das Intervall ist keine Garantie.

## 6. Android-Betriebsstrategie

### Vordergrund
Wenn PEERfect sichtbar geöffnet ist, kann die App Kontakte in begrenzten, konfigurierbaren Intervallen prüfen. Abfragen werden gebündelt, priorisiert und mit Backoff bei Fehlern reduziert.

### Hintergrund
Häufige Prüfungen sind nur über einen zulässigen, für Nutzer sichtbaren laufenden Betrieb denkbar und müssen gegen aktuelle Android-Regeln, Akkuverbrauch und Play-Richtlinien geprüft werden. WorkManager ist nicht für sekundengenaue 10-/30-Sekunden-Pings geeignet.

### App beendet / Gerät nicht verfügbar
PEERfect kann kein ausgeschaltetes, force-gestopptes oder vom Betriebssystem nicht ausgeführtes Gerät zuverlässig wecken. Es gibt keinen Push-Dienst und keine Serverantwort. Die Kontaktanzeige bleibt Unbekannt.

## 7. Diagnoseassistent

Der Diagnoseassistent darf nur beobachtete Fakten melden. Beispiele:

- „Kein PEERfect-Gerät im lokalen WLAN gefunden.“
- „Lokale Geräteerkennung möglicherweise durch Gast-WLAN oder Client-Isolation blockiert.“
- „Direkter Endpunkt nicht mehr aktuell.“
- „Keine direkte Route zum Kontakt verfügbar.“
- „Android hat die Hintergrundaktivität eingeschränkt.“
- „Ping-Antwort konnte nicht authentisiert werden.“
- „Keine frische Antwort – Status unbekannt.“

Keine Diagnose darf stillschweigend STUN, TURN, Relay, fremde Vermittlung oder Cloud-Fallback aktivieren.

## 8. Fehlerfälle und UI-Verhalten

| Situation | Ergebnis |
|---|---|
| Gültige Antwort `ONLINE` | Online |
| Gültige Antwort `BUSY` | Beschäftigt |
| Gültige Antwort `UNKNOWN` | Unbekannt |
| Timeout / keine Antwort | Unbekannt |
| Verbindung nicht möglich | Unbekannt |
| Endpunkt veraltet | Unbekannt; direkte Aktualisierung versuchen, wenn ein erlaubter Discovery-Weg besteht |
| Signatur/Identität ungültig | Unbekannt plus Sicherheitswarnung |
| Antwort abgelaufen oder Replay | Unbekannt; Antwort verwerfen |
| Nutzer verbirgt Status | Unbekannt, auch wenn Gerät erreichbar ist |

## 9. Offene Entscheidungen vor Implementierung

1. Welche geprüfte Android-Bibliothek unterstützt den benötigten direkten Transport ohne versteckte Relay-/Rendezvous-Abhängigkeiten?
2. Wie werden bestätigte Geräteschlüssel und Transportauthentisierung konkret miteinander verbunden?
3. Wie werden QR-/Einladungsdaten sicher und datensparsam aufgebaut?
4. Welche lokalen Discovery- und Berechtigungsabläufe gelten für die Ziel-Android-Version, einschließlich Android 16 und kommender lokaler Netzwerkberechtigungen?
5. Wie werden Endpunktwechsel ohne zentrale Infrastruktur praktikabel behandelt?
6. Welche Intervalle, Backoff-Regeln und Zeitlimits sind im Vordergrund sinnvoll?
7. Welche Hintergrundfunktion ist Android-konform und für Nutzer transparent?
8. Wie wird Mehrgerätebetrieb einschließlich Schlüsselwechsel und Widerruf abgebildet?

## 10. Offizielle technische Referenzen

- Android NSD / lokale Diensterkennung: https://developer.android.com/develop/connectivity/wifi/use-nsd
- Android NSD API: https://developer.android.com/reference/android/net/nsd/NsdManager
- Android 16 lokale Netzwerkzugriffe: https://developer.android.com/about/versions/16/behavior-changes-16
- Android Kryptografie: https://developer.android.com/privacy-and-security/cryptography
- Android Keystore: https://developer.android.com/privacy-and-security/keystore
- Android Foreground-Service-Typen: https://developer.android.com/develop/background-work/services/fgs/service-types
- Android Datentransfers im Hintergrund: https://developer.android.com/develop/background-work/background-tasks/data-transfer-options

**Ergebnis:** Die Ping-Nachrichtenlogik und das Statusverhalten sind als Architekturentwurf beschrieben. Direkte globale Erreichbarkeit ist nicht garantiert. Bibliothek, Transportprotokoll und Android-Betriebsmodell bleiben vor der Implementierung zu verifizieren. Keine App-Implementierung, Builds oder GitHub Actions gestartet.
