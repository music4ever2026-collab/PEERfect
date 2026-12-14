# PEERfect – Vergleich Android-P2P-Bibliotheken und Transportwege

**Stand:** 14.12.2026  
**Status:** Dokumentenbasierter Vergleich und Architektur-Empfehlung; noch keine Implementierung oder Gerätevalidierung.

## 1. Bewertungsmaßstab

Eine Lösung ist für PEERfect nur geeignet, wenn sie:
- direkte Gerätekommunikation ohne zentrale PEERfect-Infrastruktur ermöglicht,
- keinen STUN-, TURN-, Relay-, Rendezvous- oder Cloud-Fallback voraussetzt,
- Geräteidentität und Ende-zu-Ende-Sicherheit durch PEERfect zusätzlich absichern lässt,
- auf aktuellen Android-Versionen und möglichst vielen Geräten funktioniert,
- nachvollziehbare Berechtigungen und Hintergrundgrenzen besitzt.

Wichtig: Ein lokaler P2P-Transport löst nicht automatisch die Internet-Erreichbarkeit über NAT/CGNAT. Es gibt keine einzelne Bibliothek, die diese Grenze unter unseren Regeln beseitigt.

## 2. Kandidatenvergleich

| Kandidat | Geeignet für | Vorteile | Grenzen / Bewertung |
|---|---|---|---|
| Android Wi-Fi Direct (WifiP2pManager) | Direkte Verbindung nahe Geräte, auch ohne Router/Hotspot | Android-System-API; Peer Discovery, Verbindung und direkte Socket-Kommunikation; kein externer Dienst nötig | Hardware-/Herstellerverhalten und Berechtigungen testen; nur Nähebereich. **Stärkster Kandidat für lokale Hochgeschwindigkeits-P2P-Verbindung.** |
| Android NSD / DNS-SD / mDNS (NsdManager) | Geräte im selben lokalen WLAN | Android-System-API; entdeckt Dienste und liefert lokale Verbindungsdaten | Funktioniert nur im passenden lokalen Netz; Gast-WLAN/Client-Isolation/Multicast können blockieren; Android 17 führt ACCESS_LOCAL_NETWORK für breite LAN-Zugriffe ein. **Stärkster Kandidat für Discovery im gleichen WLAN.** |
| Android Bluetooth RFCOMM | Geräte in unmittelbarer Nähe | System-API; authentisierte und verschlüsselte Bluetooth-Verbindung bei sicherem RFCOMM-Socket | Langsamer und reichweitenbegrenzt; Bluetooth-Link-Authentisierung ersetzt keine PEERfect-Geräteidentität. **Guter optionaler Fallback für Nähe.** |
| Google Nearby Connections | Lokale Geräteübertragung über Bluetooth/BLE/Wi-Fi | Abstrahiert Funktechnologien; offline-fähig und bequem | Benötigt Google Play-Dienste-SDK; Google dokumentiert die Erhebung von Leistungsmetriken und Geräteinformationen. Externe SDK-Abhängigkeit passt nicht gut zum datensparsamen, systemnahen Kern. **Nicht als PEERfect-Kernabhängigkeit empfohlen.** |
| libp2p | Peer-Overlay, Discovery und Verbindungen | Umfangreiche P2P-Bausteine und Protokolle | Hole-Punching-Abläufe benötigen Koordination durch andere erreichbare Peers; AutoRelay/Circuit Relay und Bootstrap-/DHT-Strukturen widersprechen dem vollständig infrastrukturlosen Ziel. **Nicht als Kernlösung freigegeben.** |
| WebRTC / ICE | Echtzeit-Datenkanäle und Medien | Leistungsfähige Transporttechnik | ICE braucht Austausch von Verbindungsinformationen; unter der hier geltenden Regel kein STUN und keine Signalisierungs-/Rendezvous-Infrastruktur. TURN/Relay ausgeschlossen. **Derzeit nicht passend als Kerntransport.** |
| Direkte TCP-Sockets + TLS | Datenkanal über bereits vorhandene direkte IP-Route | Android-/Java-Bordmittel; keine zusätzliche P2P-Cloud-Bibliothek nötig; TLS kann PEERfect-Geräteauthentisierung ergänzen | Findet Peers nicht selbst und löst NAT/CGNAT nicht. Benötigt einen direkten Endpunkt und sichere Identitätsbindung. **Bevorzugter Transportbaustein nach erfolgreicher Discovery/Erreichbarkeit.** |

## 3. Empfohlene Architektur – modulare Android-Systembausteine

Keine einzelne Drittanbieter-P2P-Bibliothek wird zum Herzstück. Stattdessen wird eine kleine PEERfect-eigene Vermittlungsschicht über geprüften Android-System-APIs vorgesehen:

### Discovery-Module
1. **LAN-Discovery:** Android NsdManager für PEERfect-Dienste im selben WLAN.
2. **Wi-Fi-Direct-Discovery:** WifiP2pManager für direkte Geräteverbindungen ohne vorhandenen WLAN-Router.
3. **Bluetooth-Discovery:** Android Bluetooth APIs für lokale Nähe, optional.
4. **Bekannter Internet-Endpunkt:** Nur wenn eine gültige, direkte Route bereits bekannt ist. Kein automatischer öffentlicher Such- oder Vermittlungsdienst.

### Transport-Modul
- Nach Discovery wird ein direkter Socket-Kanal geöffnet.
- TLS mit gegenseitiger Geräteauthentisierung wird als Sicherheitsbaustein geprüft.
- Der bestätigte PEERfect-Geräteschlüssel muss an den Transport gebunden sein; ein erfolgreicher Funk-/Netzwerk-Pairing-Vorgang allein reicht nicht.
- Der Status-Ping läuft als kleines PEERfect-Protokoll über diesen geschützten Kanal.
- Derselbe Transport kann später für Chats und Datei-Chunks wiederverwendet werden, sofern die Sicherheitsprüfung dies bestätigt.

### Keine automatische Infrastruktur-Erweiterung
Kein STUN, TURN, Relay, zentraler Signalisierungsdienst, Rendezvous, Bootstrap-Server, DHT oder Cloud-Fallback. Kann kein direkter Pfad gefunden werden, bleibt der Status Unbekannt und der Vorgang wartet auf eine neue direkte Gelegenheit.

## 4. Android-Versionen und lokale Netzwerkberechtigungen

Die Berechtigungsstrategie muss die Ziel-SDK-Version berücksichtigen:
- Wi-Fi Direct benötigt je nach Zielversion u. a. NEARBY_WIFI_DEVICES; ältere Zielversionen können Standortberechtigungen und aktivierte Standortdienste erfordern.
- Android 16 führte die lokale Netzwerkbeschränkung zunächst als Opt-in-Testpfad ein.
- Laut aktueller Android-Dokumentation wird die lokale Netzwerkberechtigung ab Android 17 (API 37) für Apps mit Target SDK 37+ verpflichtend. Für breite lokale Netzwerksuche ist ACCESS_LOCAL_NETWORK vorgesehen.
- Android bietet bei NSD einen systemeigenen Geräteauswahldialog, mit dem Zugriff auf ein vom Nutzer ausgewähltes Gerät ohne breite lokale Netzwerkberechtigung möglich sein kann. Ob dieser Picker für die gewünschte PEERfect-Kontakt- und Hintergrundlogik ausreicht, muss geprüft werden.
- Die konkrete Manifest- und Laufzeitberechtigungsstrategie wird erst nach Festlegung der Ziel-SDK-Version ausgearbeitet.

## 5. Sicherheit – wichtige Abgrenzungen

- Bluetooth-Link-Verschlüsselung und Wi-Fi-Direct-Verbindungssicherheit sind nicht gleichbedeutend mit PEERfect-Ende-zu-Ende-Identität.
- NSD/mDNS liefert Discovery-Informationen, keine vertrauenswürdige Identität.
- IP-Adresse, Port, Gerätename und Bluetooth-Gerätename sind keine Identitätsnachweise.
- Alle gefundenen Geräte müssen als nicht vertrauenswürdig behandelt werden, bis der bestätigte PEERfect-Schlüssel geprüft wurde.
- TLS-/Schlüsselverwaltung und Zertifikatsbindung müssen mit Android Keystore und einer etablierten Implementierung umgesetzt werden; keine selbst entwickelte Kryptografie.
- Ping-Antworten bleiben auf Online, Beschäftigt und Unbekannt beschränkt. Keine Antwort oder ungültige Authentisierung bedeutet Unbekannt.

## 6. Empfehlung und Entscheidungsvorschlag

**Empfohlene technische Richtung für den nächsten Prüf- und Prototypschritt:**
1. Android NSD für gleiches WLAN.
2. Android Wi-Fi Direct für direkte lokale Geräteverbindung ohne Router.
3. Android Bluetooth RFCOMM als optionaler Nähe-Kanal.
4. Direkte Socket-Verbindungen mit geprüftem TLS-/Geräteidentitätskonzept als gemeinsamer Transport, sobald ein direkter Weg besteht.
5. Keine Google Nearby-, libp2p- oder WebRTC-Abhängigkeit im Kern, solange deren zusätzliche SDK-, Koordinations- oder Infrastrukturabhängigkeiten nicht vollständig geklärt und ausdrücklich mit den PEERfect-Regeln vereinbar sind.

Das ist eine Architektur-Empfehlung, noch keine endgültige Freigabe. Vor Implementierung sind zwei reale Android-Geräte, Herstellerunterschiede, Android-Versionen, Berechtigungen, Netzwechsel, Hintergrundzustände und direkte Verbindungswege zu testen.

## 7. Offizielle Quellen

- Android Wi-Fi Direct: https://developer.android.com/develop/connectivity/wifi/wifip2p
- Android Wi-Fi Direct API: https://developer.android.com/reference/android/net/wifi/p2p/package-summary
- Wi-Fi Direct Service Discovery: https://developer.android.com/develop/connectivity/wifi/nsd-wifi-direct
- Android Wi-Fi / NSD Überblick: https://developer.android.com/develop/connectivity/wifi
- Android NSD API und lokale Netzwerkberechtigung: https://developer.android.com/reference/android/net/nsd/NsdManager
- Android lokale Netzwerkberechtigung / Android 17: https://developer.android.com/privacy-and-security/local-network-permission
- Android Bluetooth RFCOMM: https://developer.android.com/reference/android/bluetooth/BluetoothDevice
- Android Bluetooth-Verbindungen: https://developer.android.com/develop/connectivity/bluetooth/connect-bluetooth-devices
- Google Nearby Connections Einrichtung: https://developers.google.com/nearby/connections/android/get-started
- Google Nearby Connections Datenschutz-/Datenerhebungshinweise: https://developers.google.com/nearby/connections/overview
- libp2p Hole Punching: https://libp2p.io/docs/hole-punching/

**Ergebnis:** Systemnahe Android-APIs sind der beste Ausgangspunkt für PEERfects lokale Direktverbindungen. Für globale Internet-Erreichbarkeit unter vollständigem Infrastrukturverzicht gibt es weiterhin keine allgemeine Lösung. Keine App-Implementierung, Builds oder GitHub Actions gestartet.
