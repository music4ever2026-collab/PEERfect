# PEERfect – Technische Machbarkeitsprüfung: direkte Kommunikation ohne Infrastruktur

**Stand:** 14.12.2026  
**Status:** Vorläufige Recherche; keine Implementierung und kein Praxistest.

## 1. Verbindliche Zielvorgabe

PEERfect soll ausschließlich direkt zwischen den Apps/Geräten kommunizieren. Nicht vorgesehen sind:
- eigener zentraler PEERfect-Server,
- zentraler Signalisierungs- oder Rendezvous-Dienst,
- zentrale Kontakt-/Online-Datenbank,
- STUN-/TURN-Dienst,
- Relay, Cloudspeicher oder serverseitige Pending-Warteschlange.

Die folgenden Ergebnisse bewerten diese Vorgabe. Sie ändern sie nicht.

## 2. Zentrale Erkenntnis

**Eine regelmäßige Onlineabfrage aller Internetkontakte ist ohne irgendeinen gemeinsamen Erreichbarkeits- oder Vermittlungspunkt nicht allgemein zuverlässig möglich.**

Ein Gerät kann einen Kontakt nur direkt prüfen, wenn es einen aktuell gültigen Netzwerk-Endpunkt und einen tatsächlich möglichen Rückweg kennt. Ein Kontakt kann seine IP-Adresse, seinen Port und sein Netzwerk ändern. Hinter NAT/CGNAT oder einer Firewall ist ein Gerät von außen häufig nicht direkt anwählbar.

Ein QR-Code oder ein über einen externen Kanal geteilter Einladungslink kann beim Austausch einen momentanen Satz an Verbindungs-/Identitätsdaten übermitteln. Er aktualisiert diese Daten aber nicht automatisch, wenn das Gerät später das Netzwerk wechselt. Ohne einen gemeinsamen Kontaktpunkt oder einen erneuten Austausch über einen externen Kanal können die Geräte einander dann möglicherweise nicht mehr erreichen.

Das ist keine reine Programmierlücke, sondern eine Grenze der Netzwerktopologie und der Android-Ausführungsbedingungen.

## 3. Was ohne zentrale PEERfect-Infrastruktur realistisch funktioniert

### 3.1 Gleiches lokales WLAN

Android Network Service Discovery (NSD) auf Basis von DNS-SD/mDNS kann Dienste anderer Geräte im selben lokalen Netzwerk finden. PEERfect könnte damit lokale Geräte finden, eine direkte Verbindung aufbauen und lokale Erreichbarkeit prüfen.

Grenzen:
- Funktioniert nur innerhalb eines geeigneten lokalen Netzwerks bzw. einer Netzwerkdomäne.
- Gast-WLANs, Client-Isolation, Routerkonfiguration und Multicast-Filter können die Erkennung verhindern.
- Es ist keine globale Internet-Kontaktliste und kein Verfahren für Geräte in verschiedenen Mobilfunknetzen.
- Android-Versionen und Berechtigungsregeln müssen berücksichtigt werden; für neuere Android-Versionen ändern sich lokale Netzwerkberechtigungen.

### 3.2 Bluetooth / Geräte in unmittelbarer Nähe

Android unterstützt Bluetooth-Gerätesuche und Verbindungen. Ab Android 12 sind dafür je nach Aufgabe Laufzeitberechtigungen wie BLUETOOTH_SCAN, BLUETOOTH_ADVERTISE und BLUETOOTH_CONNECT nötig.

Grenzen:
- Reichweite und Verfügbarkeit sind lokal und situationsabhängig.
- Bluetooth ist kein Ersatz für die regelmäßige Internet-Erreichbarkeitsprüfung aller Kontakte.
- Sichtbarkeit, Scanfenster, Energiesparverhalten und Nutzerberechtigungen beeinflussen die Erkennung.

### 3.3 Direkte Internetverbindung bei erreichbarem Endpunkt

Eine direkte Verbindung kann möglich sein, wenn ein Gerät eine öffentlich erreichbare Adresse/Route besitzt, beispielsweise eine passende globale IPv6-Adresse mit erlaubter Firewallregel oder eine korrekt eingerichtete Portweiterleitung.

Grenzen:
- Globale IPv6-Erreichbarkeit ist nicht auf jedem Netz vorhanden und Firewalls können eingehende Verbindungen blockieren.
- IPv4-NAT und insbesondere CGNAT verhindern häufig direkte eingehende Verbindungen.
- Öffentliche IP-Adressen und Ports können sich ändern.
- Eine manuelle Portfreigabe wäre für normale Nutzer unkomfortabel und erhöht die Anforderungen an sichere Konfiguration.

### 3.4 Out-of-band-Austausch

QR-Code, Copy/Paste oder ein vom Nutzer bewusst über einen externen Kanal geteilter Datenexport können Verbindungsdaten austauschen, ohne dass PEERfect selbst einen Vermittlungsdienst betreibt.

Grenzen:
- Die Daten können veralten.
- Ein späterer Netzwerkwechsel erfordert einen erneuten Austausch oder eine andere Erreichbarkeitsmöglichkeit.
- Ein statischer Link kann ohne auflösenden Webdienst keine aktuelle Geräteadresse nachschlagen.

## 4. Hole Punching, WebRTC und libp2p

- WebRTC benötigt für den Verbindungsaufbau den Austausch von ICE-Kandidaten über einen Signalisierungsweg. Die WebRTC-Dokumentation stellt ausdrücklich klar, dass Signalisierung nicht Bestandteil der WebRTC-Spezifikation ist. STUN/TURN liefern zusätzliche ICE-Funktionen; TURN ist ein Relay und widerspricht PEERfects Vorgabe.
- Hole Punching benötigt eine zeitliche Koordination beider Geräte. Häufig werden dafür öffentliche Adress-/Portinformationen über einen Rendezvous- oder Signalisierungspunkt ausgetauscht.
- libp2p beschreibt dezentrales Hole Punching, verwendet in den beschriebenen Abläufen jedoch erreichbare andere Peers zur Ermittlung der Erreichbarkeit und zur Synchronisierung. Die verbreitete Relay-/DCUtR-Variante nutzt zunächst einen Relay-Pfad. Ein vollständig infrastrukturloser Betrieb ist damit nicht automatisch gegeben.
- Eine DHT kann Verzeichnis-/Peer-Informationen verteilt speichern, ist aber nicht „ohne Infrastruktur“: Geräte brauchen bekannte Bootstrap-Peers oder bereits bestehende Verbindungen in das Overlay. Außerdem muss geklärt werden, wie Einträge aktuell gehalten werden und wie Offline-/Missbrauchsverhalten behandelt wird.

**Bewertung:** WebRTC/ICE, libp2p, DHT oder Hole Punching dürfen nicht als fertige Lösung übernommen werden, solange ihre konkreten Rendezvous-, Bootstrap-, STUN- und Relay-Abhängigkeiten nicht einzeln gegen die PEERfect-Regeln geprüft wurden.

## 5. Android-Hintergrundbetrieb und Intervallwunsch

Der Nutzer möchte die Onlineabfrage aller bestätigten Kontakte unabhängig von Pending-Nachrichten und mit frei wählbarem Intervall, z. B. 10 Sekunden, 30 Sekunden, 1 Minute oder eigene Zeit.

Technische Einordnung:
- WorkManager PeriodicWorkRequest hat ein Mindestintervall von 15 Minuten und kann wegen Doze/Akkuoptimierung später laufen. Er kann daher keine 10-/30-Sekunden-Prüfung garantieren.
- Häufigere Prüfungen wären nur während aktiver App-Nutzung oder über einen zulässigen, für den Nutzer sichtbaren laufenden Dienst denkbar; das muss für aktuelle Android-Versionen und Play-Store-Regeln geprüft werden.
- Ein Foreground Service bedeutet eine sichtbare Benachrichtigung und fortlaufenden Akku-/Datenverbrauch. Er darf nicht als unsichtbarer, unbegrenzter Hintergrundbetrieb dargestellt werden.
- Ausgeschaltete, force-stoppte oder vom Betriebssystem beendete Geräte können nicht zuverlässig antworten oder aus der Ferne geweckt werden.

**Folgerung:** Die Intervallauswahl kann als Nutzerpräferenz vorgesehen werden, aber nicht als Garantie für sekundengenaue Abfragen. Selbst eine perfekt getaktete Abfrage löst das Problem fehlender Netzwerkadresse/Route nicht.

## 6. Statusmodell

Die bereits vereinbarten Anzeigen bleiben sinnvoll:
- **Online:** Eine authentisierte direkte Verbindung oder ein frischer, kryptografisch bestätigter Online-Nachweis liegt vor.
- **Beschäftigt:** Vom Nutzer gewählter Präsenzstatus; nur anzeigen, wenn ein frischer Nachweis vorliegt und die Sichtbarkeit dies erlaubt.
- **Offline:** Nur verwenden, wenn das Gegenüber diesen Status selbst authentisiert mitgeteilt hat oder eine andere eindeutige, vertrauenswürdige Grundlage existiert. Ein bloßer Timeout reicht nicht.
- **Unbekannt:** Keine zuverlässige aktuelle Aussage möglich, z. B. NAT/CGNAT, Firewall, veraltete Adresse, Netzwechsel, Hintergrundbeschränkung oder Timeout.
- **Als Offline anzeigen:** Keine Online-/Zuletzt-online-Angaben oder indirekten Aktivitätshinweise offenlegen.

Ein fehlgeschlagener Verbindungsversuch darf niemals automatisch als Beweis für Offline gewertet werden.

## 7. Pending-Nachrichten

- Ausgehende Nachrichten werden verschlüsselt lokal auf dem Absendergerät gespeichert.
- Sie bleiben mit Sanduhr als „Ausstehend“ markiert, bis eine direkte Verbindung aufgebaut und der Empfang bestätigt wurde.
- Bei jeder passenden Gelegenheit – App im Vordergrund, direkte lokale Verbindung, bestätigte Erreichbarkeit oder erneuter Verbindungsversuch – kann PEERfect die Warteschlange abarbeiten.
- Der Absender muss sehen, dass eine Nachricht noch nicht zugestellt wurde.
- Ohne erreichbaren Empfänger gibt es keine serverseitige Zwischenablage und keine Garantie einer zeitnahen Zustellung.
- Pending ist damit eine lokale Ausgangswarteschlange, kein Offline-Postfach beim Empfänger.

## 8. Vorläufige Architekturvarianten

| Variante | Was sie ermöglicht | Was sie nicht löst |
|---|---|---|
| Nur lokale direkte Verfahren (WLAN-NSD/Bluetooth) | Sehr gute Nähe-/Vor-Ort-Verbindung | Keine globale Onlineabfrage über das Internet |
| Direkte Internetverbindung mit bekanntem Endpunkt | P2P bei öffentlich erreichbarer Route | NAT/CGNAT, wechselnde IPs und fehlende Erreichbarkeit |
| Manuelles erneutes Teilen von Verbindungsdaten | Infrastrukturfreier Austausch nach Netzwechsel | Keine automatische Statusaktualisierung |
| Verteiltes Peer-Overlay / DHT | Dezentrale Peer-Suche mit Bootstrap-Peers | Nicht infrastrukturfrei; Verfügbarkeit und Datenschutz komplex |
| Zentraler Rendezvous-/STUN-Dienst | Könnte Status-/Verbindungsaufbau erleichtern | Widerspricht der aktuell bestätigten Architekturvorgabe |

**Keine dieser Varianten wird ohne ausdrückliche Nutzerentscheidung als Änderung der PEERfect-Grundregel eingeführt.**

## 9. Vorläufiges Fazit und notwendige Produktentscheidung

Unter der strikten Vorgabe „keine PEERfect- oder fremde Infrastruktur, kein Rendezvous, kein STUN, kein TURN, kein Relay“ können wir lokale Verbindungen und manche direkte Internetverbindungen realisieren. Wir können aber nicht garantieren, dass alle Kontakte unabhängig von ihrem Netzwechsel jederzeit automatisch online geprüft und erreicht werden.

Damit stehen zwei Ziele in einem echten technischen Konflikt:
1. vollständige Infrastrukturunabhängigkeit;
2. automatische, regelmäßige Onlineanzeige und zuverlässige Zustellung über beliebige Internetnetze.

Beides zusammen ist mit den bisher festgelegten Mitteln nicht allgemein erreichbar. Wir sollten diese Grenze vor dem Start der Implementierung bewusst akzeptieren oder die Architektur nach ausdrücklicher Entscheidung ändern. Bis dahin bleibt die streng dezentrale Vorgabe maßgeblich.

## 10. Quellen

- Android NSD / lokale Diensterkennung: https://developer.android.com/develop/connectivity/wifi/use-nsd
- Android NSD API und Multicast-/lokale Netzwerkregeln: https://developer.android.com/reference/android/net/nsd/NsdManager
- Android Bluetooth-Berechtigungen: https://developer.android.com/develop/connectivity/bluetooth/bt-permissions
- Android PeriodicWorkRequest: https://developer.android.com/reference/androidx/work/PeriodicWorkRequest
- Android Hintergrundbeschränkungen: https://developer.android.com/develop/background-work/background-tasks/bg-work-restrictions
- WebRTC Peer Connections und Signalisierung: https://webrtc.org/getting-started/peer-connections
- libp2p Hole Punching: https://libp2p.io/docs/hole-punching/
- libp2p Rendezvous: https://libp2p.io/docs/rendezvous/
- libp2p Peer Discovery: https://github.com/libp2p/js-libp2p/blob/main/doc/PEER_DISCOVERY.md

**Wichtig:** Dies ist eine dokumentierte Vorprüfung auf Basis technischer Dokumentation, kein Geräte-/Netzwerktest. Es wurden keine App-Dateien, Builds oder GitHub Actions gestartet.


## Verbindliche Statuskorrektur vom 14.12.2026

Die frühere Statusliste wird ersetzt: **PEERfect kennt keinen Status „Offline“.** Angezeigt werden ausschließlich **Online**, **Beschäftigt** und **Unbekannt**. Online/Beschäftigt erfordern eine frische, authentisierte direkte Ping-Antwort. Jede fehlende, verspätete oder nicht verifizierbare Antwort ergibt Unbekannt. „Als Offline anzeigen“ ist nur noch der Name einer Privatsphäre-Einstellung; Kontakte sehen dabei ausschließlich Unbekannt. Es werden weder tatsächlicher Status noch Zuletzt-online- oder indirekte Aktivitätshinweise offengelegt. Ein Timeout oder fehlender Netzwerkpfad darf unter keinen Umständen als Offline interpretiert werden.
