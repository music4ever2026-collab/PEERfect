# PEERfect – direkte Kontaktannahme und Sicherheits-Prüfplan

**Stand:** 26.12.2026 · **Status:** technische Entwurfsentscheidung, keine Implementierung/Tests.  
**Ziel:** Die kleinste sichere, überprüfbare App-to-App-Verbindung vor allen Chat-, Gruppen- und Dateifunktionen.

## 1. Gemeinsame Grundlage

Android ab 10/API 29, Package `de.vold3mort.peerfect`. Ein Kontakt besteht aus einer Profil-ID, separat verankertem Recovery-Public-Key und ausdrücklich zugelassenen Geräte-IDs/SPKI-Fingerprints. Keine globale Namensregistrierung oder Namenssuche. Profilname ist lokal und kein Identitätsbeweis. Kontakte „Freund/Familie“ werden nur auf dem eigenen Gerät kategorisiert.

Drei gleichberechtigte Einstiege (QR, geteilter Einladungslink, lokale Erkennung) führen in denselben Pairing-Ablauf. Ein externer Dienst darf lediglich einen vom Nutzer geteilten statischen Einladungstext transportieren. Keine zentralen Dienste, STUN/TURN, Relays, DHT, Cloud-Fallbacks oder externe Lookup-/Token-Einlösung. Ist ein direkter Endpunkt nicht erreichbar, bleibt die Anfrage lokal ausstehend; keine Zustellungszusage.

## 2. Erstkontakt: bewusster beidseitiger Fingerprint-Abgleich

Das bestehende SecureSession-Modell verlangt vorher bestätigte Pins. Deshalb darf der Erstkontakt nicht versuchen, einen unbekannten TLS-Schlüssel automatisch zuzulassen. Es gibt einen eigenen, begrenzten Pairing-Pfad mit **vorab für diesen einzelnen Vorgang gepinnten Kandidatenschlüsseln**, nicht den normalen Anwendungs-TrustManager.

1. A wählt „Kontakt einladen“, erzeugt einen zweckgebundenen Einmalvorgang. B öffnet den QR/Link oder wählt A aus der direkten lokalen Erkennung.
2. Beide sehen einander als *Kandidaten*. Bei einseitigem QR/Link muss B seinen eigenen öffentlichen Fingerprint/Antwortcode an A zurückgeben (zweiter QR oder bewusst geteiltes Antwortpaket). Alternativ tauschen beide beim lokalen Auffinden ihre Kandidateninformationen aus und vergleichen die vollständigen Fingerprints unabhängig, z. B. persönlich oder per bereits bekanntem Gesprächskanal. Ohne diesen beidseitigen Abgleich keine bestätigte Identität. Keine automatische Annahme aus Name, IP, QR-Scan oder Linkbesitz.
3. Der vollständige SHA-256-Fingerprint des DER-SPKI wird für die konkrete Rolle, Geräte-ID, Vorgangs-ID und kurze Gültigkeitsdauer als Kandidatenpin gehalten. UI darf den Fingerprint gruppieren und vergleichen lassen, aber nicht nur die letzten vier Zeichen als Identitätsprüfung verwenden.
4. Über einen direkt verfügbaren Endpunkt TLS 1.3 und gegenseitige Zertifikatsprüfung mit den exakt erwarteten Kandidatenpins durchführen. Beide Rollen verlangen den TLS-Schlüsselbesitznachweis. Kein Trust-all oder Überspringen der Zertifikatsstruktur/Signatur/Gültigkeit. Ein reiner Kandidaten-Pairing-Kanal ist noch keine freigegebene SecureSession.
5. Einladungstoken und frische unabhängige Challenges innerhalb dieses TLS-Kanals prüfen. Beide Geräte signieren bzw. bestätigen den zweckgebundenen, eindeutigen Vorgang. Die gemeinsame Sitzung bindet die gegebenen Gerätekennungen und Fingerprints; Identität aus der TLS-Authentisierung muss mit dem Paket übereinstimmen.
6. Beide Personen bestätigen die Kontaktbindung ausdrücklich. Erst der lokal dauerhaft gespeicherte Freigabedatensatz erlaubt einen neuen regulären TLS-Handshake. Bis dahin keinerlei Ping-/Präsenz-, Chat-, Gruppen-, Datei- oder Anrufzugriff. Ablehnung, unbekannter Schlüssel, Widerruf, Ablauf oder Unterbrechung schließen den Kandidatenkanal.
7. Wenn nur eine Seite bestätigt hat, bleibt der Vorgang dort ausstehend. Die Bestätigung der anderen Seite muss später über einen neu authentisierten direkten Kandidatenkanal nachgeholt werden. Keine implizite Entscheidung aus einem Socket-Erfolg. Vorläufige Entscheidung nicht als Kontakt anzeigen.

Ein vertrauenswürdiges Altgerät kann ein neues Gerät vorstellen, aber nie die individuelle Freigabe durch weitere Kontakte ersetzen. Smartphone-Recovery folgt dem getrennten [Recovery-Entwurf](ARCHITEKTUR_RECOVERY_ROTATION_UND_BACKUP.md). Für Erstkontakt, Zusatzgerät, Recovery, Gruppenbeitritt und Ankerrotation sind unterschiedliche Zwecke/Erlaubnisse vorzusehen.

## 3. Einladungspaket und Grenzen – Protokollentwurf

Eine Einladung ist ein signiertes Paket aus öffentlichen Identitätsdaten und einem vertraulich zu behandelnden Einmal-Token; nicht öffentlich posten. Sie enthält **keine privaten Schlüssel oder Nachrichten**. Kanonische DER-Struktur mit fester Feldreihenfolge und Längen; Standard-ECDSA P-256/SHA-256 über die unveränderten DER-Nutzdaten, nicht über freie JSON-Texte. Exakte Zweckkennung und Version sind mit signiert. Vor dem endgültigen Datenformat Gerätekompatibilität und Größen des QR-Codes messen.

| Feld | Vorläufige Spezifikation |
|---|---|
| Protokollzweck | PEERfect/contact-invite/v1, Antwort und Annahme erhalten jeweils eigene Zweckkennung |
| Profil-/Geräte-ID | je 16 Zufallsbytes, getrennte Kennungen |
| SPKI und Schlüsselversion | DER P-256-SPKI, monotone positive Version |
| Recovery-Anker | öffentlicher P-256-SPKI und Version; Übernahme nur bei bestätigtem Erstkontakt |
| Vorgangs-ID | 128 Zufallsbits |
| Token | 256 Zufallsbits; lokal nur Hash und Zustand speichern; keine Logs |
| Gültigkeit | Vorgang standardmäßig 10 Minuten, vorläufiges Limit; monotone lokale Zeit zur Challenge-Prüfung; erneute Einladung nach Ablauf |
| Kandidat | maximal 4 explizit geteilte, direkte TCP-Endpunkte, Port 1–65535 oder lokaler Discovery-Verweis; Validierung und Nutzerbezug erforderlich |
| Anzeigename | begrenzt, lokal beschreibend; kein Identitätsnachweis |
| Signatur | DER ECDSA-Signatur zu den kanonischen Nutzdaten |

- Token wird erst nach abgeschlossener dauerhafter Annahme als verbraucht markiert; bei gleichzeitigem Einlösen nur ein gebundener Kandidat, kein doppelter Kontakt. Ein abgelehnter Vorgang wird gesperrt; erforderliche neue Anfrage erhält neues Token. Identische Wiederholung nach Verbindungsabbruch idempotent.
- Der Aussteller prüft sein tatsächlich existierendes Token, den Zweck, die Vorgangs-ID, die lokale Gültigkeit und den erlaubten Kandidaten; ein fremdes, selbst erzeugtes Paket genügt nicht. Kein zentraler Einlösedienst und kein blindes Vertrauen in Uhrzeit.
- Vor Parsing begrenzte Nutzdaten (Entwurf: maximal 16 KiB je Paket, QR/URI jeweils nur bis zur nachgewiesenen praktischen Kapazität; darüber kein automatischer Fragmentierungs- oder Cloud-Fallback). Keine beliebigen Weiterleitungen, URL-Aufrufe, Netzwerk-Scans oder Downloads allein aufgrund eines Links. Endpunkte als untrusted behandeln; nur nach bewusstem Kontaktversuch verbinden, keine automatischen internen/IP-Range-Scans.
- Keine vollständigen Tokens/Fingerprints/Adressen im Diagnoseprotokoll; für synthetische Testfälle kurze Testlabels. Keine Werbung/Analytics. Veraltete Adressen sind nur Kandidaten; bekannte Kontakte müssen neue Verbindungsdaten direkt und authentisiert austauschen.
- Die App darf keine global eindeutigen Nicknames garantieren, da es kein globales Verzeichnis gibt. Anzeige gleichnamiger Personen anhand bestätigter Geräte/Fingerprints unterscheiden.

## 4. Zustandsübergänge und Fehler

`UNKNOWN → INTRO_PENDING → CANDIDATE_PINNED → PAIRING_TLS → WAITING_CONFIRMATION → CONFIRMED → SECURESESSION`.

Bei Verbindungsabbruch wird die TLS-Sitzung verworfen; neue Challenge und vollständige gegenseitige Authentisierung. Kandidatenzustand hat eine lokale Ablaufgrenze; bestätigte Kontaktbindung bleibt getrennt. Sperr-/Widerrufsereignisse haben Vorrang. Kein Übergang von UNKNOWN oder PAIRING_TLS direkt zu einem Feature-Kanal. Irreversible Daten-/Freigabeoperationen erst nach vollständiger regulärer SecureSession. Begrenzung je Gerät (Vorschlag: maximal 3 parallele Pairing-Vorgänge, je Kontakt 1, temporäre lokale Sperre bei wiederholten ungültigen Versuchen), keine dauerhafte Sperre legitimer Nutzer durch fremde, nicht authentisierte IP-Pakete.

## 5. Freigabegates und reproduzierbare Prüfungen

Diese Reihenfolge ist bewusst klein. Keine vollständige App und keine Produktivdaten in einem Machbarkeits-Prototyp; nur synthetische Schlüssel und Testpayloads.

| Gate | Testziel | Bestehensbedingung |
|---|---|---|
| G0 | Architektur-/Abhängigkeitsreview | Keine verbotene Infrastruktur, keine Secrets/realen Kontaktdaten; einzelne Gerätefreigabe. Review bevor Code als produktiv gilt. |
| G1 | Nicht exportierbarer Keystore-Schlüssel | P-256 erzeugen, Zertifikat mit erwarteten Extensions bereitstellen, SPKI speichern, Signaturprobe; PrivateKey nicht exportierbar; StrongBox nur wenn verfügbar. Standard-KeyManager zuerst, kontrollierter referenzbasierter X509ExtendedKeyManager nur falls nötig. |
| G2 | TLS 1.3 mTLS auf Loopback und zwei Geräten | Beide Rollen, exakte Pins, richtiges Zertifikatsprofil; keine TLS-1.2-Verbindung, kein anwendungsseitiges Senden vor Abschluss. Nachweisen, dass Wiederverbindung volle Identitätsprüfung erzwingt; Resumption/0-RTT nicht als Abkürzung verwenden, Plattformgrenzen ehrlich dokumentieren. |
| G3 | Negativtests | Falscher Pin, unbekanntes/abgelaufenes/widerrufenes Zertifikat, falscher Key Usage/EKU, falsche Kurve, fehlendes Client-Zertifikat, gleiche Geräte-ID mit anderem SPKI, wiederholte Challenge: Verbindung geschlossen, keine Nutzdaten. |
| G4 | Pairing isolieren | QR/Link/Discovery führen zum selben Ablauf. Kandidat mit gültigem TLS und gestohlenem Token ohne Gegeneinwilligung bleibt gesperrt; sämtliche Feature-Kanäle vor beiderseitiger Annahme gesperrt. Abbruch/gleichzeitige Annahme/Token-Replay erzeugen maximal einen Datensatz. |
| G5 | Recovery | RFC-konforme CMS-Datei auf zwei Geräten verifizieren, falsches Kennwort und Manipulation abweisen, separat jeden Kontakt freigeben, kompromittierten/älteren Anker zurückweisen, ältere Version nicht still akzeptieren. |
| G6 | Direkte Transportwege | Zuerst TCP im selben WLAN, dann Wi-Fi Direct, Bluetooth RFCOMM nur nach sicherem TLS-over-Stream-Machbarkeitsnachweis; Internet nur bei tatsächlich direkt erreichbarem Endpunkt. Kein unsicherer Transportersatz. |
| G7 | Status und Lifecycle | Nur Online/Beschäftigt/Unbekannt; verschleierter Status immer Unbekannt; Timeout/Netzwechsel/force stop nie Offline. Android 10 und aktuelles Gerät, Energiesparmodus und Hintergrund testen. |
| G8 | Daten/Restore/Resource-Limits | Prozessabbruch, Sperre, Backup/Restore, fehlerhaftes Paket, Zeitüberschreitung und Netzwerkwechsel: keine implizite Freigabe, keine unbeschränkte Speicher-/CPU-Last, keine Schlüssel/Token in Logs. |

Erst nach positiver Prüfung G1–G4 und Recovery G5 (sowie Review) konkrete Feature-Implementierung freigeben. G6/G7 sind separate reale Netz-/Gerätetests, nicht durch einen grünen Build ersetzbar. Ein fehlgeschlagener Test wird dokumentiert, nicht durch weichere Sicherheitsvorgaben grün gemacht. Testmatrix ab API 29 und aktuellem Android, möglichst zwei OEMs, Tests A/B in beiden Rollen. Echte Gerätedaten niemals in öffentlichen Repo-Logs ablegen. Keine Router-/Firewall-/Geräteeingriffe ohne separate Freigabe.

## 6. Status und Referenzen

- [x] Direkter Erstkontakt/Pairing vom normalen SecureSession-Pfad getrennt.
- [x] Einladung, Token, Rückkanal, beidseitige Freigabe, Abbruch und Replay konzeptionell definiert.
- [x] Abnahmereihenfolge für minimalen Sicherheitskern, Recovery und reale direkte Transportwege definiert.
- [ ] Datenformat/Provider praktisch verifizieren; spätere Werte anhand Messungen präzisieren, ohne Mindest-Sicherheitsregeln abzuschwächen.
- [ ] Noch kein Code, kein Prototyp, kein Build, keine Aktion ausgeführt.

Referenzen: [Android Keystore](https://developer.android.com/privacy-and-security/keystore), [Android SSLSocket](https://developer.android.com/reference/javax/net/ssl/SSLSocket), [TLS 1.3 RFC 8446](https://www.rfc-editor.org/rfc/rfc8446), [X.509 RFC 5280](https://www.rfc-editor.org/rfc/rfc5280), [SecureSession-Entwurf](ARCHITEKTUR_SECURESESSION_UND_GERAETEIDENTITAET.md), [Direktverbindungs-Praxistestplan](PRAXISTESTPLAN_DIREKTVERBINDUNGEN_UND_PING.md).
