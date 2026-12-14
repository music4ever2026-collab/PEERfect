# PEERfect – Architektur des zentralen Verbindungsmanagers

**Stand:** 14.12.2026  
**Status:** Architekturentwurf; keine Implementierung und kein Gerätetest.

## 1. Ziel und feste Grenzen

Der Verbindungsmanager (intern vorläufig `PeerConnectionManager`) ist die gemeinsame Schaltstelle für direkte App-zu-App-Verbindungen. Er stellt Ping, Einzelchat, Sprach-/Videoanrufen und Dateifreigaben dieselbe geprüfte Verbindungsschicht bereit.

Verbindliche Grenzen:
- ausschließlich direkte Verbindungen zwischen PEERfect-Geräten;
- kein zentraler PEERfect-Server, kein Verzeichnis, kein Signaling, kein Rendezvous;
- kein STUN, TURN, Relay, DHT-/Bootstrap-Dienst oder Cloud-Fallback;
- keine fremde Vermittlung und keine stille Ausweichroute;
- kein Offline-Präsenzstatus: nur Online, Beschäftigt, Unbekannt;
- ein fehlgeschlagener Verbindungsversuch ist kein Beweis, dass ein Kontakt offline ist.

Der Manager darf einen anderen direkten Transportweg versuchen. Er darf niemals die Infrastrukturregeln umgehen.

## 2. Schichtenmodell

1. **PeerIdentityStore** – liest bestätigte Kontakt-/Geräteidentitäten und widerrufene Schlüssel. Keine Netzwerksuche.
2. **DiscoveryCoordinator** – koordiniert ausschließlich erlaubte Discovery-Adapter.
3. **CandidateRegistry** – verwaltet kurzlebige, nicht vertrauenswürdige Verbindungskandidaten.
4. **RouteSelector** – bewertet direkte Kandidaten nach Erreichbarkeit, Vertrauensprüfung, Stabilität, Kosten und Nutzerkontext.
5. **TransportAdapters** – öffnen direkte Kanäle über Wi-Fi Direct, LAN/NSD oder Bluetooth.
6. **SecureSession** – authentisiert beide PEERfect-Geräte kryptografisch und schützt den Kanal.
7. **ConnectionSession** – hält Zustand, Lebensdauer, Heartbeat, Fehler und kontrollierte Transportwechsel.
8. **FeatureChannels** – stellen typisierte Kanäle für Ping, Chat, Call-Control und Dateiübertragung bereit.
9. **Diagnostics** – liefert beobachtete Fakten und verständliche Fehlergründe; schaltet keine Infrastruktur ein.

Discovery, Transport und PEERfect-Identität sind getrennte Verantwortlichkeiten. Ein gefundener Gerätename, eine IP-Adresse oder ein Bluetooth-Gerät ist niemals allein vertrauenswürdig.

## 3. Direkte Discovery-Adapter

### A. LAN / NSD
- Dienst nur während einer aktiven, erlaubten Sichtbarkeits-/Discovery-Phase veröffentlichen.
- NSD findet PEERfect-Dienste im selben lokalen Netzwerk und liefert aktuelle Serviceinformationen.
- IP-Adressen nicht dauerhaft als stabile Identität speichern; Adressen können sich ändern.
- Bei Android 17 / Target SDK 37+ lokale Netzwerkberechtigung oder geeigneten systemvermittelten NSD-Picker berücksichtigen.
- Gastnetz, Client-Isolation, Multicast-Filter und Berechtigungsverweigerung als normale Fehlerfälle behandeln.

### B. Wi-Fi Direct
- Peer Discovery und Verbindung über Android WifiP2pManager.
- Nach Gruppenbildung direkte Socket-Verbindung zum vom Android-Framework gelieferten Gruppenendpunkt.
- Verbindung und Gruppe nach Ende der Sitzung sauber abbauen, sofern nicht eine andere aktive Funktion sie benötigt.
- Hardware-, Hersteller-, Berechtigungs- und Parallelitätsverhalten auf realen Geräten testen.

### C. Bluetooth RFCOMM
- Nur als Nähe-Transport.
- Sicheren RFCOMM-Kanal verwenden; PEERfect-Geräteidentität zusätzlich auf Anwendungsebene prüfen.
- Nicht als Internettransport oder globaler Presence-Mechanismus behandeln.

### D. Bekannter direkter Internet-Endpunkt
- Nur verwenden, wenn Endpunktdaten aktuell, vom Kontakt authentisiert über einen bereits vereinbarten Out-of-Band-Weg ausgetauscht und direkt erreichbar sind.
- Keine automatische öffentliche Adresssuche, kein Rendezvous und kein Hole-Punching-Koordinator.
- Netzwerkwechsel oder veralteter Endpunkt führt zu erneuter erlaubter Discovery bzw. Unbekannt.

## 4. Zustandsmaschine

`IDLE → DISCOVERING → CANDIDATES_FOUND → CONNECTING → AUTHENTICATING → SECURE → ACTIVE`

Fehler-/Abbruchpfade:
- `DISCOVERING → WAITING`: kein direkter Kandidat gefunden.
- `CONNECTING → CANDIDATES_FOUND`: einzelner Transportversuch fehlgeschlagen; nächsten gültigen direkten Kandidaten prüfen.
- `AUTHENTICATING → REJECTED`: Identität, Schlüsselbindung, Protokollversion oder Frischeprüfung ungültig. Kandidat verwerfen und Sicherheitsdiagnose ausgeben.
- `SECURE/ACTIVE → DEGRADED`: Kanal instabil oder Netzwerkwechsel erkannt.
- `DEGRADED → CONNECTING`: kontrollierte Wiederverbindung über einen erlaubten direkten Kandidaten.
- `DEGRADED → WAITING`: kein direkter Weg verfügbar.
- jeder Zustand → `CLOSED`: Nutzer beendet, Kontakt widerrufen/blockiert oder Sicherheitsrichtlinie verlangt Abbruch.

Ein Timeout setzt den Kontaktstatus nicht auf Offline. Präsenz wird nur aus einer frischen, authentisierten Ping-Antwort abgeleitet.

## 5. Kandidatenbewertung und Auswahl

Zuerst harte Ausschlusskriterien:
- Kandidat gehört nicht zur bestätigten Kontakt-/Geräteidentität;
- Transport ist nicht direkt oder seine Route ist nicht nachvollziehbar;
- Schlüssel ist widerrufen, Authentisierung schlägt fehl oder Protokoll ist inkompatibel;
- benötigte Berechtigung fehlt;
- Verbindung würde einen verbotenen Vermittlungs-/Relay-Dienst verwenden.

Nur danach erfolgt die Auswahl. Reihenfolge ist keine starre globale Rangliste; der Manager bewertet die konkrete Sitzung:
- **Vertrauenswürdigkeit:** Muss vollständig erfüllt sein.
- **Erreichbarkeit:** Direkter Handshake tatsächlich möglich.
- **Stabilität:** Erfolgreiche Handshakes, Abbrüche und aktuelle Netzqualität.
- **Kosten:** Akku, Datenvolumen und Nutzerpräferenz.
- **Zweck:** Dateiübertragung bevorzugt stabilen Durchsatz; Ping benötigt geringe Latenz und minimale Aktivität; Anruf benötigt gleichmäßige Echtzeitqualität.
- **Nutzerkontext:** aktive Auswahl/Pairing und explizite Berechtigungen haben Vorrang.

Die Auswahl darf keine erfundenen Bandbreitenwerte oder Verfügbarkeitsprognosen verwenden. Messwerte sind nur nach realer Messung bekannt.

## 6. Verbindungswechsel und parallele Wege

- Discovery-Adapter dürfen parallel nach Kandidaten suchen, sofern Berechtigungen und Akku-/Systemgrenzen dies erlauben.
- Verbindungsaufbau wird begrenzt und dedupliziert: nicht mehrere identische Versuche gegen denselben Peer/Transport gleichzeitig.
- Ein aktiver sicherer Kanal bleibt bestehen, solange er gesund ist.
- Bei Degradation darf ein zweiter direkter Kanal vorbereitet werden. Er wird erst nach vollständiger Geräteauthentisierung und Feature-Protokollprüfung aktiv.
- Keine unkontrollierte Doppelzustellung: Nachrichten erhalten eindeutige IDs; Empfänger dedupliziert bestätigte IDs.
- Dateiübertragungen nutzen Chunk-IDs, Hash-Prüfung und bestätigte Offsets; nach Kanalwechsel nur verifizierte, noch fehlende Chunks fortsetzen.
- Anrufe dürfen nur wechseln, wenn Medien-/Call-Protokoll und Nutzererlebnis dies sicher unterstützen; andernfalls Anrufqualität melden oder Verbindung kontrolliert beenden.
- Kein stiller Wechsel in ein anderes Netzwerk mit unerwarteter Daten-/Kostenwirkung, wenn die Nutzerpräferenz dies untersagt.

## 7. Gemeinsame Session und Feature-Kanäle

Eine authentisierte Session enthält:
- lokale und entfernte PEERfect-Geräte-ID;
- bestätigte Schlüsselversion/Fingerprint;
- Transporttyp und aktuelle Route;
- Session-ID und Protokollversion;
- Erstellungs-/Ablaufzeit und letzte authentisierte Aktivität;
- Status (connecting, secure, active, degraded, waiting, closed);
- unterstützte Feature-Protokolle.

Feature-Kanäle:
- **Ping:** kleine, kurzlebige Anfrage/Antwort mit Nonce, Request-ID, Ablaufzeit und Statuswert Online/Beschäftigt/Unbekannt.
- **Chat:** verschlüsselte Nachricht mit eindeutiger Nachrichten-ID und Empfangsbestätigung.
- **Call-Control/Media:** eigener Echtzeitkanal mit expliziter Sitzungsfreigabe.
- **Dateien:** verschlüsselte Chunk-Übertragung mit Integritätsprüfung und Resume-Metadaten.

Feature-Kanäle erhalten keine direkten Android-Discovery- oder Socket-Implementierungen. Sie sprechen ausschließlich mit dem Session-Interface.

## 8. Netzwerk- und Lebenszyklusbeobachtung

- ConnectivityManager NetworkCallback meldet Änderungen an verfügbaren/default Netzwerken; er beweist nicht, dass ein bestimmter Kontakt erreichbar ist.
- Bei Netzwerkwechsel aktuelle Sessions prüfen, nicht blind als tot markieren.
- NSD-Serviceinformationen aktualisieren statt alte IP-Adressen endlos wiederzuverwenden.
- Discovery und Heartbeats im Vordergrund dürfen häufiger laufen, wenn der Nutzer die Funktion aktiv verwendet.
- Hintergrundintervalle sind Best-Effort und durch Android Doze, Prozesslebenszyklus, Foreground-Service-Regeln und Akkuoptimierung begrenzt.
- Kein Versprechen sekundengenauer Hintergrund-Pings oder zuverlässiger Weckbarkeit.
- Adapter, Receiver, NetworkCallbacks, Sockets und Locks müssen bei Ende/Fehler korrekt abgemeldet/freigegeben werden.

## 9. Diagnosecodes

| Code | Beobachteter Sachverhalt | Anzeige |
|---|---|---|
| PERMISSION_REQUIRED | notwendige Android-Berechtigung fehlt | Berechtigung für lokale Geräteverbindung fehlt |
| NO_LOCAL_PEERS | Discovery fand keinen lokalen Peer | Kein PEERfect-Gerät in direkter Nähe gefunden |
| NSD_BLOCKED_OR_ISOLATED | NSD erfolglos; Isolation/Multicast möglich, nicht bewiesen | Lokale Suche erfolglos; Gastnetz oder Router-Isolation prüfen |
| WIFI_DIRECT_UNSUPPORTED | Android meldet P2P nicht unterstützt | Wi-Fi Direct wird auf diesem Gerät nicht unterstützt |
| BLUETOOTH_UNAVAILABLE | Bluetooth nicht verfügbar/freigegeben | Bluetooth-Verbindung derzeit nicht verfügbar |
| ENDPOINT_STALE | authentisierter Endpunkt nicht mehr erreichbar/aktuell | Verbindungsdaten sind nicht mehr aktuell |
| DIRECT_ROUTE_UNAVAILABLE | kein direkter Pfad aufgebaut | Keine direkte Verbindung möglich |
| AUTHENTICATION_FAILED | Peer-Identität/Schlüsselprüfung fehlgeschlagen | Geräteidentität konnte nicht bestätigt werden |
| NETWORK_CHANGED | Netzwerkwechsel beobachtet | Netzwerk hat gewechselt; direkte Verbindung wird neu geprüft |
| BACKGROUND_RESTRICTED | OS-/Lifecycle-Einschränkung beobachtet | Android schränkt Hintergrundaktivität ein |
| SESSION_DEGRADED | aktiver Kanal erfüllt Qualitätskriterien nicht | Verbindung instabil |
| STATUS_UNKNOWN | keine frische authentisierte Ping-Antwort | Status unbekannt |

Diagnosen beschreiben nur beobachtete Fakten. Vermutete Ursachen müssen als Vermutung gekennzeichnet sein.

## 10. Sicherheit und Missbrauchsschutz

- Jeder Transport beginnt als nicht vertrauenswürdig.
- Geräteidentität wird über bestätigte PEERfect-Schlüssel gebunden; TLS allein mit beliebigem Zertifikat reicht nicht.
- Gegenseitige Authentisierung, Protokollversion, Nonce/Replay-Schutz, Ablaufzeiten und Schlüsselwiderruf prüfen.
- Keine privaten Schlüssel in Logs, Diagnoseexporten oder Netzwerkpaketen.
- Rate-Limits für Discovery, Handshakes, Ping und fehlgeschlagene Authentisierungen.
- Unbekannte Peers erhalten keinen Zugriff auf Chat, Dateien, Kontaktstatus oder Gruppen.
- Kein Statusleck über Fehlermeldungen, Zuletzt-online, Transportauswahl oder Diagnoseansichten.

## 11. Testmatrix vor Implementierungsfreigabe

Mit mindestens zwei realen Android-Geräten und später mehreren Herstellern testen:
1. gleiches privates WLAN;
2. Gast-WLAN und Client-Isolation;
3. Wi-Fi Direct ohne Router;
4. Bluetooth-Nähe;
5. WLAN zu Mobilfunk und Mobilfunk zu Mobilfunk;
6. IPv4, IPv6 und Dual Stack, soweit vorhanden;
7. Wechsel zwischen WLAN und Mobilfunk während Ping, Chat und Dateiübertragung;
8. Berechtigungen erlaubt, verweigert und später entzogen;
9. App Vordergrund, Hintergrund, Doze und Energiesparen;
10. Peer nicht erreichbar, Endpunkt veraltet, Schlüsselwechsel und widerrufenes Gerät;
11. Abbruch während Datei-Chunk und Wiederaufnahme;
12. Anruf während Netzwerkwechsel.

Jeder Test protokolliert Gerät/Android-Version, Netzwerkart, Berechtigungszustand, beobachteten Transport, Dauer und Ergebnis. Keine erfundenen Erfolgswerte.

## 12. Offene Freigaben vor Implementierung

- Konkrete TLS-Bibliothek und gegenseitige PEERfect-Geräteauthentisierung.
- Exaktes Mapping von PEERfect-Geräteschlüssel auf TLS-Peeridentität.
- Verbindungspriorisierung und nutzerseitige Kosten-/Akkupräferenzen.
- NSD-Picker oder breite lokale Netzwerkberechtigung ab Android 17.
- Wi-Fi-Direct- und Bluetooth-Kompatibilität auf Zielgeräten.
- Feature-Protokollversionen, Session-Rekey und Mehrgerätewiderruf.
- zulässiger Android-Hintergrundbetrieb und Benachrichtigungskonzept.

## 13. Offizielle Android-Referenzen

- Wi-Fi Direct Überblick und Socket-Transfer: https://developer.android.com/develop/connectivity/wifi/wifip2p
- WifiP2pManager API: https://developer.android.com/reference/android/net/wifi/p2p/WifiP2pManager
- NSD API und Service-Updates: https://developer.android.com/reference/android/net/nsd/NsdManager
- Android lokale Netzwerkberechtigung: https://developer.android.com/privacy-and-security/local-network-permission
- Android Bluetooth-Verbindungen: https://developer.android.com/develop/connectivity/bluetooth/connect-bluetooth-devices
- ConnectivityManager NetworkCallback: https://developer.android.com/reference/android/net/ConnectivityManager.NetworkCallback
- Netzwerkstatus lesen und Callback-Lebenszyklus: https://developer.android.com/develop/connectivity/network-ops/reading-network-state

**Ergebnis:** Ein gemeinsamer, modularer Verbindungsmanager ist als Architektur beschrieben. Er ermöglicht die geordnete Nutzung erlaubter direkter Transportwege, kann aber keine globale Erreichbarkeit über NAT/CGNAT garantieren. Keine App-Implementierung, Builds oder GitHub Actions gestartet.
