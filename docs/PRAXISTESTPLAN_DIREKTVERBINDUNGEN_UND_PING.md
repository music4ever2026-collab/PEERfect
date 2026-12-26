# PEERfect – Praxistestplan für direkte Verbindungen und Status-Pings

**Stand:** 14.12.2026  
**Status:** Geplanter Testplan; noch nicht auf Geräten ausgeführt.  
**Voraussetzung:** Zwei Android-Geräte mit PEERfect-Testversion. Keine zentrale Infrastruktur, kein STUN, TURN, Relay, Rendezvous oder Cloud-Dienst.

## 1. Testziel

Vor der Auswahl und Implementierung des endgültigen Verbindungsprotokolls wird geprüft, unter welchen realen Netzbedingungen zwei PEERfect-Geräte einander direkt finden, verbinden und authentisiert prüfen können.

Der Test soll keine allgemeine Erreichbarkeit versprechen. Er soll die tatsächlich funktionierenden Kombinationen, Fehlerbilder und Grenzen dokumentieren.

## 2. Testmatrix

| ID | Gerät A | Gerät B | Ziel / Erwartung |
|---|---|---|---|
| T01 | Gleiches WLAN | Gleiches WLAN | Lokale Erkennung (NSD/mDNS) und direkter Verbindungsaufbau |
| T02 | Gleiches WLAN | Gleiches WLAN mit Gast-/Client-Isolation | Erkennung/Verbindung kann blockiert sein; Fehler muss verständlich angezeigt werden |
| T03 | WLAN A | Anderes WLAN B | Prüfen, ob ein bekannter direkter Endpunkt erreichbar ist |
| T04 | WLAN | Mobilfunk | Direkte Erreichbarkeit abhängig von NAT, Firewall und Adressierung |
| T05 | Mobilfunk A | Mobilfunk B | Typischer schwieriger Fall mit Carrier-NAT/CGNAT |
| T06 | IPv4 | IPv4 | Erreichbarkeit und NAT-Verhalten dokumentieren |
| T07 | IPv6 | IPv6 | Globale IPv6-Adresse und eingehende Firewallfreigabe getrennt prüfen |
| T08 | Dual Stack | Dual Stack | Tatsächlich verwendeten Verbindungsweg dokumentieren |
| T09 | Verbindung aktiv | WLAN/Mobilfunk-Wechsel | Alte Verbindung muss abbrechen/erneuert werden; veraltete Endpunkte nicht als Offline werten |
| T10 | App im Vordergrund | App im Vordergrund | Häufige Ping-Anfragen und Antwortzeiten messen |
| T11 | App im Vordergrund | App im Hintergrund | Antwortverhalten und Android-Einschränkungen beobachten |
| T12 | App aktiv | Gerät gesperrt / Energiesparen | Verzögerung, Ausfall und Wiederaufnahme dokumentieren |
| T13 | App aktiv | Gerät ausgeschaltet oder force-stopped | Keine Antwort; Status darf nicht als sicher Offline behauptet werden |
| T14 | Bluetooth-Nähe | Bluetooth-Nähe | Lokale Geräteerkennung und direkte Verbindung als separate Alternative prüfen |

Nicht jeder Testfall muss bei jedem Router oder Mobilfunkanbieter identisch ausfallen. Anbieter, Routermodell, Android-Version, Berechtigungen und Energiespareinstellungen werden protokolliert.

## 3. Ablauf je Test

1. Beide Geräte und Android-Versionen notieren.
2. Netztyp, WLAN-/Mobilfunkanbieter, IPv4-/IPv6-Verfügbarkeit und relevante Routeroptionen dokumentieren, soweit sichtbar.
3. PEERfect auf beiden Geräten öffnen und Kontaktidentität/Fingerprint verifizieren.
4. Lokale Erkennung bzw. bekannten direkten Endpunkt testen.
5. Ping-Anfrage auslösen und Antwort, Laufzeit sowie Verbindungsweg protokollieren.
6. Netzwechsel, Hintergrundwechsel oder Energiesparzustand gezielt testen.
7. Test wiederholen, um Zufallsergebnisse auszuschließen.
8. Ergebnis als „funktioniert“, „eingeschränkt“, „nicht erreichbar“ oder „nicht aussagekräftig“ einordnen.

Keine Portfreigaben, VPN-Änderungen oder Routerkonfigurationen ohne ausdrückliche Zustimmung des Geräte-/Netzwerkeigentümers.

## 4. PEERfect-Ping – Produktverhalten

Eine Ping-Anfrage ist mehr als ein ICMP-Ping: Sie ist eine kleine, authentisierte PEERfect-Anfrage zwischen zwei bekannten Apps.

Wenn das Zielgerät die Anfrage empfängt und beantworten kann, enthält die Antwort den aktuell freigegebenen Präsenzstatus:

- **Online**
- **Beschäftigt**
- **Unbekannt** – wenn keine frische, verlässliche Ping-Antwort vorliegt oder der Kontakt seinen Status verbirgt.
- **„Als Offline anzeigen“** – Privatsphäre-Einstellung, bei der die Ping-Antwort nach außen ausschließlich Unbekannt signalisiert; der tatsächliche Status wird nicht verraten.

Einen Status „Offline“ gibt es nicht. Beschäftigt antwortet ausdrücklich mit Beschäftigt.

**Keine Antwort** ist kein Statuspaket und bedeutet für die anfragende App **Unbekannt**. Timeout, NAT/CGNAT, Firewall, veraltete Netzwerkdaten, Energiesparen oder beendete App dürfen nicht als Beweis für Offline interpretiert werden.

### Sicherheitsanforderungen an Ping

- Anfrage und Antwort gehören zur bestätigten Kontakt-/Geräteidentität.
- Antwort kryptografisch authentisieren; keine selbst erfundenen kryptografischen Verfahren.
- Anfrage mit zufälliger Nonce/Anfragekennung versehen und in der Antwort spiegeln, damit alte Antworten nicht als aktuelle Präsenz gelten.
- Antwortzeitpunkt bzw. kurze Gültigkeitsdauer prüfen; verspätete Antworten nicht als aktuellen Status anzeigen.
- Keine unnötigen persönlichen Inhalte übertragen.
- Ping-Antworten dürfen keine Statusinformationen offenlegen, die durch „Als Offline anzeigen“ verborgen werden sollen.
- „Beschäftigt“ verhindert die Ping-Antwort nicht. Es ist eine Statusinformation, keine Netzwerksperre.
- Ping-Frequenz begrenzen und bündeln, um Akku, Datenvolumen und Privatsphäre zu schonen.

## 5. Auswertungskriterien

Für jeden Testfall erfassen:

- direkte Erkennung möglich (ja/nein),
- direkter Verbindungsaufbau möglich (ja/nein),
- Ping-Antwort empfangen (ja/nein),
- gemeldeter Status,
- Antwortzeit und Streuung,
- Verhalten bei Timeout und Netzwechsel,
- Akku-/Datenverbrauch, soweit messbar,
- Android-Berechtigungen und Hintergrundzustand,
- reproduzierbare Fehlermeldung bzw. Diagnosehinweis.

Ein erfolgreicher lokaler Test beweist keine Internet-Erreichbarkeit. Ein erfolgreicher Test mit einem Mobilfunkanbieter beweist keine allgemeine Erreichbarkeit über andere Netze.

## 6. Diagnoseassistent

Wenn ein Direktversuch scheitert, soll PEERfect die Ursache soweit möglich eingrenzen, ohne eine falsche Gewissheit zu erzeugen. Denkbare Hinweise:

- „Geräte im selben WLAN können einander nicht erkennen.“
- „Lokale Geräteerkennung könnte durch Gast-WLAN oder Client-Isolation blockiert sein.“
- „Keine direkte Route zum Kontakt verfügbar.“
- „Netzwerkadresse möglicherweise veraltet – Kontakt muss Verbindungsdaten erneut direkt austauschen.“
- „Android schränkt Hintergrundaktivität ein.“
- „Status derzeit unbekannt; es wurde keine gültige Ping-Antwort empfangen.“

Die Diagnose darf keine zentrale Vermittlung oder Relay-Fallbacks aktivieren.

## 7. Offene technische Entscheidungen

- Konkrete Android-P2P-Bibliothek und Transportprotokoll.
- Sicherer direkter Verbindungsaufbau bei lokalem WLAN und über erreichbare Internet-Endpunkte.
- Aktualisierung veralteter Endpunktdaten ohne zentralen Rendezvous-Dienst.
- Geeignete Android-Strategie für häufige Prüfungen im Vordergrund und bei sichtbarem Hintergrunddienst.
- Konkrete Ping-Intervalle, Timeouts, Wiederholungslogik und Akku-Grenzen.
- Kryptografisches Nachrichtenformat für Anfrage, Nonce, Statusantwort und Geräteidentität.

Diese Punkte werden erst nach Dokumentenprüfung und Praxistests festgelegt. Die Testmatrix ist keine Zusage, dass alle Netzwerkkombinationen funktionieren.

## 8. Verbindliche Grenzen

- Kein zentraler PEERfect-Server, kein Verzeichnis, kein Rendezvous, kein STUN, kein TURN, kein Relay und keine Cloud-Zwischenspeicherung.
- Kein Offline-Status und keine automatische Ableitung eines solchen Status aus Timeout oder Nichterreichbarkeit.
- Keine Garantie sekundengenauer Hintergrundabfragen auf Android.
- Keine Implementierung oder Änderung an der Architektur allein aufgrund eines erfolgreichen Einzelfalls.

**Status:** Testplan und Ping-Verhalten konzeptionell festgehalten. Noch keine Praxistests, App-Implementierung, Builds oder GitHub Actions gestartet.


## Verbindliche Statuskorrektur vom 14.12.2026

Die Statusauswertung kennt ausschließlich **Online**, **Beschäftigt** und **Unbekannt**. Einen Status „Offline“ gibt es nicht. Auch ein ausgeschaltetes oder force-gestopptes Gerät wird auf der Kontaktseite als Unbekannt dargestellt, weil PEERfect dessen tatsächlichen Zustand nicht zuverlässig feststellen kann. „Als Offline anzeigen“ führt ebenfalls ausschließlich zu Unbekannt.


## Ergänzung 26.12.2026 – Sicherheit vor Netztests

Vor dem ersten realen Ping sind die Sicherheits-Gates G1–G4 des [Pairing- und Sicherheits-Prüfplans](ARCHITEKTUR_PAIRING_UND_SICHERHEITSPRUEFPLAN.md) nachzuweisen. Recovery separat mit G5 abnehmen. Netzwerk- und Geräteprüfungen folgen G6/G7; keine fremden Endpunkte, keine Routeränderungen ohne Freigabe. Testresultate bleiben offen bis echte Messungen vorliegen.
