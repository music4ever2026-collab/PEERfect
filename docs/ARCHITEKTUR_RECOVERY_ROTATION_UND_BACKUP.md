# PEERfect – Recovery, Schlüsselrotation und Backup

**Stand:** 26.12.2026  
**Branch:** development · **Paket:** Sicherheitsarchitektur, keine App-Implementierung  
**Voraussetzungen:** Android 10/API 29+, TLS 1.3, direkte App-to-App-Verbindungen, individuelle Geräteannahme. Package-ID `de.vold3mort.peerfect` bleibt unverändert.

## 1. Was die Recovery-Datei wirklich wiederherstellt

Der separate Profil-Recovery-Schlüssel dient ausschließlich dazu, gegenüber einem früheren Kontakt die Kontinuität der Profilidentität nachzuweisen. Er ist kein TLS-Geräteschlüssel, keine Kontaktliste, kein Chatarchiv und keine globale Freigabe. Ein neues Gerät erhält eine neue Geräte-ID sowie einen neuen, nicht exportierbaren Android-Keystore-Schlüssel. Der Kontakt muss genau dieses Gerät einzeln annehmen. Die Dateiverschlüsselung schützt gegen unbefugtes Lesen, nicht gegen unbegrenzte Offline-Kennwortversuche mit einer kopierten Datei; ein starkes Kennwort bleibt wesentlich.

Eine zufällige Profil-ID bleibt bei regulärer Recovery-Rotation unverändert. Damit eine Wiederherstellung ohne Altgerät möglich ist, darf die Datei nicht allein den privaten PKCS#8-Schlüssel enthalten. Sie braucht auch die Profil-ID und den aktuellen Schlüsselstand. Die ursprüngliche Idee, ein frisch installiertes Gerät prüfe den alten lokalen Kontakt-Pin, ist ohne Altgerät nicht erfüllbar:

- Export am bestehenden Gerät: gegen den dort bereits verankerten Schlüssel prüfen.
- Import ohne Altgerät: kryptografische Integrität, konsistente Schlüsselstruktur und Schlüsselbesitz prüfen. Die Anzeige lautet zunächst „Recovery-Datei geprüft“, nicht „Alle Kontakte wiederhergestellt“.
- Jeder Kontakt prüft beim Wiederverbinden separat gegen seinen eigenen unabhängig gespeicherten alten Profil-Recovery-Anker. Ein aus der Datei abgeleiteter Public Key ist keine unabhängige Vertrauensquelle.

## 2. Dateiformat und technische Korrektur des Vorentwurfs

Name weiterhin **PEERfect_Recovery.pfr**. CMS AuthEnvelopedData (RFC 5083/5084) mit einem Passwortempfänger bleibt die Grundlage. Die Kombination RFC 3211 PasswordRecipientInfo und RFC 3394 AES Key Wrap aus dem früheren Text ist für diesen PWRI-KEK-Mechanismus nicht korrekt. RFC 3211 §2.3 definiert einen eigenen standardisierten Wrap-Ablauf mit einer CBC-Blockchiffre; die Bouncy-Castle-Implementierung unterscheidet diese vom RFC-3394-Wrap. CBC dient hier allein dem Schlüssel-Wrapping, **nicht** der Inhaltsverschlüsselung. AES-256-GCM mit vollständiger Tagprüfung bleibt unverändert.

| Parameter | Entwurf V1 |
|---|---|
| CMS ContentInfo | AuthEnvelopedData; ein PasswordRecipientInfo, Version 0, eingebetteter Inhalt id-data |
| KDF | PBKDF2-HMAC-SHA-256 expliziter PRF, exakt 600.000 Iterationen, zufälliger 16-Byte-Salt, KEK 32 Byte |
| CEK-Wrapping | id-alg-PWRI-KEK (RFC 3211) mit AES-256-CBC und zufälligem 16-Byte-IV |
| CEK/Inhalt | zufälliger 32-Byte-CEK je Export; AES-256-GCM, 12-Byte-Nonce, 16-Byte-Tag |
| Passwort | NFC, UTF-8, mindestens 16 Unicode-Codepoints, maximal 256 als vorläufiges UX-Limit; lange zufällige Passwörter empfohlen |
| Grenzen | vorläufig maximal 32 KiB CMS-Datei, maximal 8 KiB authentisierter Payload; exakt ein Empfänger, keine unbekannten Algorithmen/Versionen oder unnötigen unauthentisierten Attribute |

Keine eigene Chiffre, KDF oder Wrap-Routine. AlgorithmIdentifier, Parameter, Längen und Empfängerzahl **vor** der KDF prüfen; keine Bibliotheksdefaults übernehmen. Ein später abweichender Work-Factor erfordert ein explizit geprüftes Versionsprofil. Kein Rückfall auf SHA-1, schwache Iterationen oder unauthentisierten Inhalt; Tag vollständig prüfen, bevor Schlüsselmaterial geparst oder verwendet wird. Keine gefährlichen Streaming-Teilresultate. ASN.1-Beschränkungen, Definite-Length-/DER-Interoperabilität und Parser-Tiefenlimits sind Abnahmekriterien, keine bereits erfolgte Implementierung.

### Minimale authentisierte Nutzdaten

Kandidat: eng definierte ASN.1-DER-SEQUENCE, durch die CMS-Bibliothek kodiert. Kein eigenes Verschlüsselungsformat. Felder in dieser Reihenfolge:

1. formatVersion INTEGER (=1)
2. profileId OCTET STRING (16 zufällige Bytes, bei Rotation konstant)
3. anchorVersion INTEGER (1 bis maximal 2^63-1; keine Überläufe)
4. recoverySpki OCTET STRING (DER SubjectPublicKeyInfo, EC P-256)
5. recoveryPrivateKey OCTET STRING (DER PKCS#8 PrivateKeyInfo, EC P-256)

Exakte Feldzahl, kanonisches DER und keine nachfolgenden Daten; Key-Typ, Kurve und abgeleiteten Public Key prüfen. Signaturprobe mit frischer Nonce gegen die SPKI. Private-Key-Daten niemals in Logs. Keine Kontakte, Adressen, Chattexte, Geräteprivatschlüssel oder Lizenzdaten in dieser Datei. Rotationsnachweise sind separate öffentliche signierte Metadaten; nach vollständigem Datenverlust fehlen sie möglicherweise. Ohne sie können Kontakte, die noch den alten Anker besitzen, den Übergang nicht automatisch prüfen. Dies muss die UI erklären; eine neue unabhängige Kontaktbestätigung ist dann erforderlich. Ein optionaler separater, bewusst exportierter Kontakt-/Metadatenbestand ist eine spätere Produktfrage.

**Bibliothekskandidat:** Bouncy Castle Java `bcprov-jdk18on`, `bcpkix-jdk18on` und erforderliches `bcutil-jdk18on`, alle dieselbe geprüfte Releaseversion. Die dokumentierte 1.85-API bietet `CMSAuthEnvelopedDataGenerator`, `JcePasswordRecipientInfoGenerator`, `JceCMSContentEncryptorBuilder`, `CMSAuthEnvelopedData` und `JcePasswordAuthEnvelopedRecipient`; aktuelle offizielle Releaseübersicht nennt 1.87. Vor Integration die dann aktuelle gepatchte stabile Version fest pinnen und deren Release Notes/Advisories, Artefaktprüfsummen, Android-R8/MinSDK und Abhängigkeitsbaum prüfen. Explizites BC-Providerobjekt nur für lokale CMS-Vorgänge verwenden; keinen Systemprovider global ersetzen, insbesondere AndroidKeyStore/JSSE nicht verändern. Android-Kompatibilität ist noch nicht praktisch nachgewiesen. Kein Relay, keine Telemetrie oder Netzwerkabhängigkeit der Recovery-Routine.

## 3. Rotation und Widerruf – geplante technische Regel

### Regulärer Wechsel bei sicher verfügbarem Altschlüssel

1. Neue unabhängige EC-P-256-Recovery-Autorität erzeugen; alte Version + 1.
2. Versionierten kanonischen Übergangsdatensatz erstellen (Zweck „PEERfect/recovery-rotation/v1“, Profil-ID, alte/neue Version, alte/neue vollständige SPKI-Fingerprints, neue SPKI, zufällige 128-Bit-Übergangs-ID). Alter und neuer Schlüssel signieren exakt denselben Datensatz.
3. Neue verschlüsselte Datei schreiben, rücklesen und gegen den neuen Public Key verifizieren. Alte Datei nicht überschreiben, solange der neue Export fehlerhaft oder unbestätigt ist.
4. Signierten Übergang über direkt authentisierte Verbindung an bekannte Kontakte übermitteln. Jeder Kontakt prüft die bisherige verankerte Version, beide Signaturen und den neuen Schlüsselbesitz; er bestätigt den neuen Anker ausdrücklich. Kein Wechsel aufgrund von Zeitstempel allein.
5. Lokal höchsten akzeptierten Stand, aktuellen SPKI und Übergangs-ID atomar speichern. Eindeutige Wiederholung idempotent. Gerätfreigaben bleiben getrennt: Ankerwechsel allein schaltet kein Gerät frei.
6. Alten privaten Schlüssel nur geschützt/offline aufbewahren, solange die sichere Übergabe noch nicht abgeschlossen ist; vor endgültiger Entfernung geprüfte neue Sicherung und signierten Übergang sicherstellen. Zur Nachweisverteilung ist später nur der gespeicherte signierte Übergang nötig, nicht der alte private Schlüssel. Manuell vorhandene Offline-Kopien kann PEERfect nicht zuverlässig vernichten.

Kontakte erhalten den Status „ausstehend“, „bestätigt“ oder „abgelehnt/erneut prüfen“. Nicht erreichbare Kontakte müssen später selbst bestätigen. Kein Zwang, den alten Schlüssel als regulär nutzbaren Anker auf dem neuen Gerät unbegrenzt zu behalten.

### Kompromittierung / Verlust des Recovery-Schlüssels

- Verdächtigen Schlüssel sofort lokal sperren, auch wenn er noch Signaturen erzeugen kann. Eine Signatur dieses Schlüssels reicht nicht zum Ankerwechsel oder zur Gerätefreigabe.
- Wenn ein weiterhin vertrauenswürdiges Gerät existiert, kann dieses über die bereits ausdrücklich bestätigte Geräteidentität die neue Recovery-Autorität vorstellen. Der Empfänger prüft seine eigene Gerätefreigabe, fordert neuen Schlüsselbesitz nach und bestätigt den Wechsel pro Kontakt. Das ist keine globale Delegation.
- Hat der Kontakt nur den kompromittierten Schlüssel als Vertrauensanker und kein vertrauenswürdiges Altgerät, gibt es keinen sicheren automatischen Identitätswechsel; neue Profilidentität bzw. unabhängiger persönlicher Neuabgleich.
- Offline-Kontakte erfahren von einer Sperre erst bei direktem Austausch. Es gibt keine Garantie sofortiger globaler Widerrufszustellung. Alte Recovery-Dateien können bei uninformierten Kontakten weiterhin eine Gefahr sein.
- Bei parallelen Übergängen mit gleicher Version, unterschiedlichen Nachfolgeschlüsseln oder unvollständiger Kette: blockieren, Konflikt anzeigen, unabhängig verifizieren. Kein „letzter Zeitstempel gewinnt“. Einmal bekannte höhere Version niemals durch niedrigere ersetzen. Nach Verlust aller lokalen Zustandsdaten verbleibt der Anti-Rollback-Anker beim jeweiligen Kontakt.

## 4. Wiederverbindung nach Verlust aller Geräte

**Kein Kontaktverzeichnis und keine heimliche Signalisierung.** Die Datei enthält keine Adressen oder Kontakte. Hat der Nutzer kein Altgerät, müssen erreichbare Kontakte z. B. per persönlichem QR-Kontaktpaket bzw. Einladungslink erneut direkt gefunden werden. Links übertragen nur das vom Menschen geteilte statische Einladungspaket, keine Nachrichten/Dateien. NAT/CGNAT können den direkten Pfad weiterhin verhindern.

Sicherer Erstkontakt als Vorschlag, getrennt von SecureSession:

- Vor bestätigtem Kontakt gibt es ausschließlich einen restriktiven, explizit gestarteten Pairing-/Recovery-Pfad. TLS 1.3/mTLS, separate auf die konkrete zuvor über QR bzw. unabhängig verglichenen Fingerprints beschränkte Pins, keine automatische TrustManager-Freigabe unbekannter Zertifikate.
- Der Kontakt stellt eine frische Einmal-Challenge (mindestens 256 Zufallsbits) für genau dieses neue Gerät. Der Nachweis bindet Zweck, Protokollversion, Profil-ID, Recovery-Ankerversion, beide Geräte-IDs und SPKI-Fingerprints, Anfrage-ID und Challenge. Die Signatur darf nicht für Rotation, Widerruf oder andere Kontakte wiederverwendbar sein. Das neue Gerät beweist zusätzlich Besitz seines TLS-Geräteschlüssels.
- Recovery-Public-Key und Version gegen den lokal zuvor gespeicherten Kontaktanker prüfen, einschließlich Widerruf und Konfliktstand. Der Empfänger verwendet seinen eigenen lokalen Anzeigenamen; kein vom Antragsteller frei wählbarer Text im Sicherheitsdialog.
- Pairing-Kanal akzeptiert nur die minimalen Anfrage-/Entscheidungsnachrichten. Keine Präsenz, Chats, Gruppen, Anrufe, Dateien, Kontaktliste, Rechteänderung oder automatische Einladungen. Verbindungs-/Payload-Limits, lokale Rate-Limits, maximal 10 Minuten Anfragegültigkeit und frische Challenge bei Wiederverbindung als Vorschlag; kein globales Zeitvertrauen.
- Dialog: „[Vertrauter Anzeigename] möchte ein neues Gerät verbinden“; getrennte Anzeige alter/neuer Geräte-ID/Fingerprint, „Recovery-Nachweis geprüft“ nur nach echter Prüfung. Schaltflächen **Wieder annehmen** und **Ablehnen**, beide gleich gut erreichbar.
- Nach beidseitiger ausdrücklicher lokaler Bestätigung atomar genau die neue Gerätebindung speichern. Verlorenes Altgerät gesondert sperren; nicht automatisch alle anderen Geräte widerrufen. Neue reguläre SecureSession vollständigen Handshake durchführen lassen. Ablehnung/Abbruch/Timeout lässt den Zustand gesperrt. Doppelte Requests erzeugen keine zweite Freigabe.
- Ausstehende Entscheidungen sind lokal verschlüsselt, einmalige IDs persistent und begrenzt; private Recovery-Schlüssel während einer interaktiven Aktion nur kurz im Speicher halten. Kein dauerhaft entsperrter Recovery-Schlüssel im Hintergrund.

## 5. Android-Speichern, Backup, Passwort-UX

- System-Dateiauswahl SAF `ACTION_CREATE_DOCUMENT` bzw. `ACTION_OPEN_DOCUMENT`, `CATEGORY_OPENABLE`, `EXTRA_LOCAL_ONLY=true`; vorgeschlagener Name und lokaler Download-/Dokumente-Ordner. Keine Vollspeicherberechtigung. Der Local-only-Hinweis ist keine beweisbare Garantie, dass fremde Provider oder Gerätesync nie hochladen; unbekannte/nicht sicher lokale Anbieter ablehnen im strikten Modus. Optional `MediaStore.Downloads` als kontrollierter lokaler Exportpfad untersuchen; Android empfiehlt SAF für allgemeine Dokumente.
- Export nur nach bewusstem Klick. Ciphertext vollständig im begrenzten Arbeitsspeicher erstellen, neue Datei schreiben, schließen, erneut lesen und kryptografisch prüfen. Keine alte Sicherung automatisch überschreiben; fehlgeschlagene neue Datei nach Möglichkeit entfernen, sonst Nutzer auf defekten Export hinweisen. URI-Berechtigungen nur so lange nötig. Zweite Offline-Kopie empfehlen; die App betreibt keine Cloud-Sicherung.
- Kennwort separat eingeben und bestätigen; Hilfe zu Passwortmanager/zufälligen Wörtern, keine Speicherung, keine automatische Zwischenablage. Sensibler Bildschirm mit `FLAG_SECURE`, deaktiviertem Formular-State-Save und ohne Diagnose-/Crash-Inhalte; bestmögliches Löschen von Char-/Byte-Arrays, keine Garantie gegen kompromittiertes OS oder fremde IME. Fehlermeldung neutral. Bei App-Wechsel/Abbruch/Timeout sperren und Klartext verwerfen.
- `android:allowBackup="false"` sowie explizite vollständige Ausschlüsse für API 29/30 `fullBackupContent` und API 31+ `dataExtractionRules` **sowohl cloud-backup als auch device-transfer** in allen verwendeten Domänen (root, file, database, sharedpref, external und eventuell device-protected). Kein BackupAgent, der Daten wieder einschließt. Recovery-interne Zustände, Gerätepins und Sperrstände zusätzlich unter `noBackupFilesDir` bzw. streng gerätegebunden verschlüsselt; kein Klartext-Schlüssel auf Disk.
- Android weist darauf hin, dass OEMs `allowBackup=false` bei direkter Gerätemigration unterschiedlich behandeln. Deshalb Restore niemals als Vertrauensnachweis behandeln. Keystore-Besitz und lokaler Bindungszustand bei jedem Initialisieren prüfen; fehlt etwas, alte Freigaben sperren. Negative Tests mit Android-Backups und OEM-Transfer verpflichtend.
- Die vom Nutzer manuell exportierte externe Datei ist außerhalb der App-Backup-Regeln. Nutzer kann sie löschen, kopieren oder mit einem anderen Dienst synchronisieren; PEERfect kann deren gesamte Lebensdauer nicht kontrollieren.

## 6. Prüfliste vor Freigabe

- [x] Alte Kombination RFC 3394/PWRI-KEK anhand RFC und Bouncy-Castle-Quellcode korrigiert.
- [x] Bibliothekskandidat, Dateimetadaten, Rotation, Konflikte, individueller Kontaktablauf, lokale Ablage und Backup-Härtung spezifiziert.
- [ ] Review der vorgeschlagenen Format-/Protokollgrenzen, Schlüsselrotation und expliziter Freigabe.
- [ ] Bibliothek gepinnt und Security-/Lizenz-/Abhängigkeitsprüfung; kein Netzwerkzugriff im Recovery-Paket.
- [ ] Synthetische Referenzdatei (nur Testschlüssel); interoperabel auf JVM und mindestens zwei echten Android-Geräten ab API 29; Unicode-Kennwort, falsches Kennwort, manipulierter GCM-Tag/Ciphertext/AAD, Wrapper/PRF/Salt/Iteration/Nonce-Fehler, falsche Kurve/SPKI, doppelte Felder, zusätzliche Empfänger, übergroße/tief verschachtelte ASN.1, Abbruch/Prozesskill/toter Provider; kein Klartext oder Secrets auf Disk/in Logs.
- [ ] Positiv- und Negativtests für mTLS/Pinning in beiden Rollen, Pairing strikt getrennt, kein Featurezugriff vor Freigabe.
- [ ] Rotation: A bestätigt, B offline, C lehnt ab; Wiederholung, falsche Version, Konflikt, kompromittierter Altanker, verlorenes Gerät, Restore eines älteren Exportes. Kein implizites Vertrauensupgrade.
- [ ] Export/Import über lokalen Speicher/USB und Android-Backup/OEM-Geräteübertragung. Kein Chat-/Kontaktbackup.
- [ ] Erst nach Review und ausdrücklich freigegebenem Machbarkeitstest mit App-Code beginnen. Keine Builds oder Actions jetzt.

## Offizielle Quellen (recherchiert am 26.12.2026)

- [RFC 3211 §2.2/2.3](https://datatracker.ietf.org/doc/html/rfc3211), [RFC 5652](https://datatracker.ietf.org/doc/html/rfc5652), [RFC 5083](https://www.rfc-editor.org/rfc/rfc5083), [RFC 5084](https://www.rfc-editor.org/rfc/rfc5084), [RFC 8018](https://www.rfc-editor.org/rfc/rfc8018)
- [BC PasswordRecipientInfoGenerator – Algorithmusprüfung](https://github.com/bcgit/bc-java/blob/main/pkix/src/main/java/org/bouncycastle/cms/PasswordRecipientInfoGenerator.java), [BC JcePasswordRecipientInfoGenerator – RFC3211-Wrapper](https://github.com/bcgit/bc-java/blob/main/pkix/src/main/java/org/bouncycastle/cms/jcajce/JcePasswordRecipientInfoGenerator.java), [BC JcePasswordAuthEnvelopedRecipient](https://downloads.bouncycastle.org/java/docs/bcpkix-jdk15to18-javadoc/org/bouncycastle/cms/jcajce/JcePasswordAuthEnvelopedRecipient.html), [BC Releases](https://www.bouncycastle.org/download/bouncy-castle-java/)
- [Android Auto Backup](https://developer.android.com/identity/data/autobackup), [Android SAF](https://developer.android.com/training/data-storage/shared/documents-files), [Intent.EXTRA_LOCAL_ONLY](https://developer.android.com/reference/android/content/Intent#EXTRA_LOCAL_ONLY), [Android Shared Storage](https://developer.android.com/training/data-storage/shared/media), [Android FLAG_SECURE](https://developer.android.com/security/fraud-prevention/activities)

Recherche und Architekturprüfung sind kein Nachweis funktionierender Software. Keine Bibliothek installiert, kein Code kompiliert und kein Gerätetest durchgeführt.
