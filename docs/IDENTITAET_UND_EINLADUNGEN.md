# PEERfect – Identitäten, Familienbeitritt und Gerätevertrauen

**Stand:** 13.12.2026  
**Status:** Architekturentwurf – konkrete Sicherheits- und UX-Entscheidungen vor Implementierung prüfen  
**Arbeitsbranch:** `development`  
**Android Application ID:** `de.vold3mort.peerfect`

Dieses Dokument beschreibt einen Vorschlag für die Identitäts- und Einladungsarchitektur. Es trennt bereits feststehende Produktvorgaben von noch offenen Entscheidungen. Es ist ausdrücklich noch keine Implementierungsfreigabe.

## 1. Sicherheitsziele

- Es gibt keine öffentliche Benutzerliste und keine offene Familiensuche.
- Familienmitgliedschaft entsteht ausschließlich durch eine gültige Einladung und einen nachvollziehbaren Beitritts-/Freigabeprozess.
- Eine Telefonnummer oder E-Mail-Adresse allein darf niemals als Identitätsnachweis gelten.
- Personenidentität und einzelne Geräte werden getrennt verwaltet.
- Nachrichten- und Dateiberechtigungen werden an kryptografisch bestätigte Identitäten und aktive Geräte gebunden.
- Ein widerrufenes Mitglied oder Gerät darf künftig keine neuen Inhalte abrufen oder neue Verbindungen aufbauen.
- Bereits heruntergeladene oder zuvor entschlüsselte Kopien können durch einen Widerruf nicht zuverlässig zurückgerufen werden.

## 2. Getrennte Identitätsebenen

### Familienbereich
- Eindeutige, zufällig erzeugte Family-ID.
- Enthält die Mitgliedschaften, Rollen und Freigaberegeln einer privaten Familie.
- Keine öffentliche Auffindbarkeit anhand des Familiennamens.
- Ein Familienname ist reine Anzeigeinformation und kein Sicherheitsmerkmal.

### Person
- Eindeutige, zufällig erzeugte Personen-ID.
- Eigene kryptografische Identität mit öffentlichem Identitätsschlüssel.
- Anzeigename und optionale Kontaktinformationen sind veränderbare Profildaten, keine Identitätsbeweise.
- Eine Person kann mehrere zugelassene Geräte besitzen.

### Gerät
- Jedes Smartphone/Tablet erhält eine eigene Geräte-ID und ein eigenes kryptografisches Schlüsselpaar.
- Private Geräteschlüssel werden, soweit vom Gerät unterstützt, hardwaregeschützt über Android Keystore verwaltet und nicht im Klartext exportiert.
- Ein Gerät muss einer bereits bestätigten Person zugeordnet und ausdrücklich zugelassen sein.
- Verbindungen und Berechtigungsprüfungen müssen sowohl die Person als auch das konkrete Gerät berücksichtigen.

Die endgültige Wahl von Schlüsseltypen, Signaturformaten, Rotation und Wiederherstellung ist vor der Implementierung anhand etablierter Bibliotheken und Android-Unterstützung festzulegen. Keine Eigenentwicklung kryptografischer Verfahren.

## 3. Erststart und Familiengründung – Vorschlag

1. Nutzer installiert PEERfect und startet die Ersteinrichtung.
2. App erzeugt lokal die Identität und das erste Geräteschlüsselpaar.
3. Nutzer legt einen Anzeigenamen fest.
4. Nutzer erstellt einen neuen Familienbereich. Dieses erste Konto wird zunächst als **Familienverwalter** geführt.
5. Die App zeigt einen einmaligen Einladungsweg an, über den weitere Familienmitglieder beitreten können.
6. Vor Freigabe des neuen Mitglieds wird dessen Identität bzw. Geräte-Fingerabdruck für den Verwalter nachvollziehbar angezeigt und bestätigt.

Die Rolle des ersten Familienverwalters ist ein Vorschlag. Regeln für mehrere Verwalter, Übergabe und Wiederherstellung müssen noch festgelegt werden.

## 4. Einladung und Beitritt – sicherer Ablauf als Zielbild

Bevorzugter UX-Entwurf: QR-Code plus alternativ manuell eingebbarer Kurzcode.

- Ein Verwalter erstellt eine Einladung für genau einen Familienbereich.
- Die Einladung enthält einen kryptografisch zufälligen, ausreichend langen Einmal-Token. Der Token wird nicht aus Familienname, Telefonnummer oder fortlaufender ID abgeleitet.
- Serverseitig wird möglichst nur ein sicherer Hash des Tokens zur Prüfung gespeichert.
- Einladung ist zeitlich begrenzt, nur einmal verwendbar und kann vom Verwalter vor Verwendung widerrufen werden.
- Die Einladung ist an den vorgesehenen Beitrittsvorgang gebunden; sie darf nicht als dauerhaftes Familienpasswort funktionieren.
- Nach dem Scan bzw. der Codeeingabe erzeugt das neue Gerät seine eigene Identität und sendet einen Beitrittsantrag.
- Der Verwalter sieht den Anzeigenamen und eine eindeutige Geräte-/Identitätsprüfung und bestätigt oder lehnt den Antrag ab.
- Erst nach ausdrücklicher Freigabe wird die Mitgliedschaft aktiv und das Gerät erhält die notwendigen Berechtigungen.
- Ein abgelaufener, bereits benutzter oder widerrufener Token wird abgewiesen.

Der QR-Code/Kurzcode ist nur der Einstieg in den Beitrittsprozess. Er ersetzt nicht die kryptografische Identitätsprüfung und darf allein keine dauerhafte Berechtigung erteilen.

## 5. Geräte hinzufügen, verlieren und widerrufen

### Neues Gerät einer bekannten Person
- Neues Gerät erzeugt ein eigenes Schlüsselpaar.
- Ein bereits zugelassenes Gerät oder ein definierter Wiederherstellungsprozess bestätigt das neue Gerät.
- Das neue Gerät erhält eine eigene Geräte-ID; es übernimmt nicht einfach den privaten Schlüssel eines alten Geräts.
- Jede Gerätefreigabe wird protokolliert und ist widerrufbar.

### Verlorenes oder ausgetauschtes Gerät
- Familienverwalter bzw. berechtigte Person kann das konkrete Gerät sperren.
- Gesperrte Geräte dürfen keine neuen Signalisierungs- oder P2P-Sitzungen autorisieren.
- Schlüssel und Sitzungstokens dieses Geräts werden serverseitig bzw. bei den Peers als widerrufen behandelt.
- Bereits lokal gespeicherte Dateien und bereits erstellte Kopien können nicht fern gelöscht werden.

### Person verlässt die Familie
- Mitgliedschaft wird deaktiviert und alle zugehörigen Geräte werden für den Familienbereich widerrufen.
- Neue Nachrichten, Freigaben und Dateiübertragungen werden verweigert.
- Bereits erhaltene Inhalte bleiben außerhalb der technischen Rückrufmöglichkeit.

## 6. Rollenmodell – vorläufiger Vorschlag

| Rolle | Vorgesehene Aufgabe |
|---|---|
| Familienverwalter | Einladungen erstellen/widerrufen, Mitglieder und Geräte verwalten, Verwalterrechte vergeben |
| Mitglied | Chats nutzen und Inhalte gemäß den jeweiligen Freigaben verwenden |

Wichtig: Die Rolle als Familienverwalter darf nicht automatisch bedeuten, dass private Chats oder nicht freigegebene Dateien anderer Mitglieder lesbar sind. Familienverwaltung und Inhaltszugriff sind getrennte Berechtigungsbereiche.

Ob mehrere Verwalter möglich sind, wie ein Verwalter ersetzt wird und welche Rechte Kinder-/Unterkonten benötigen, bleibt offen.

## 7. Signalisierungsdienst und Metadaten

Der Signalisierungsdienst vermittelt ausschließlich die für Verbindungsaufbau und Mitgliedschaft nötigen Informationen. Er ist kein Vertrauensanker für die Identität und kein Speicher für Datei- oder Nachrichteninhalte.

Vor Implementierung festzulegen:
- welche minimalen Konten-/Geräte-/Familienmetadaten der Dienst benötigt,
- wie diese Daten authentifiziert und gegen Manipulation geschützt werden,
- wie lange Einladungen, Verbindungsinformationen und technische Protokolle bestehen bleiben,
- wie der Dienst gegen Enumeration, Token-Raten und unberechtigte Beitrittsversuche geschützt wird.

Keine öffentliche Familien- oder Benutzersuche. Keine Dateiübertragung über den Signalisierungsdienst; die festgelegte Direkt-P2P-Regel bleibt bestehen.

## 8. Noch offene Entscheidungen

1. **Wiederherstellung:** Wie kann ein Nutzer nach Verlust aller Geräte seine Person wiederherstellen, ohne eine Hintertür in die Ende-zu-Ende-Verschlüsselung einzubauen? Optionen wie Recovery-Code, offline verwahrter Wiederherstellungsschlüssel oder bestätigte Geräteübertragung sind zu prüfen.
2. **Verwaltermodell:** Nur ein Verwalter oder mehrere? Wie wird ein Verwalter ersetzt?
3. **Einladungsfreigabe:** Soll ein Einladungsantrag immer vom Verwalter bestätigt werden, oder darf eine Einladung bereits eine eng begrenzte Vorabfreigabe enthalten?
4. **Mitgliedschaft:** Darf eine Person mehreren Familienbereichen angehören?
5. **Kinder-/Unterkonten:** Werden sie als eigenständige Personen mit eingeschränkten Rechten oder als verwaltete Profile modelliert?
6. **Serverbetrieb:** Wer betreibt den Signalisierungsdienst und welche minimalen Metadaten sind akzeptabel?

Diese Punkte dürfen nicht stillschweigend durch die Implementierung entschieden werden.

## 9. Nicht-Ziele

- Keine öffentliche Benutzer- oder Familiensuche.
- Keine Anmeldung allein über Telefonnummer oder E-Mail.
- Kein gemeinsames Familienpasswort als Ersatz für Geräteidentitäten.
- Keine unbestätigten Geräte.
- Kein automatischer Relay-Fallback für Dateiübertragungen.
- Kein Zugriff des Familienverwalters auf private Inhalte allein aufgrund seiner Verwaltungsrolle.
- Keine Behauptung, dass Widerruf bereits heruntergeladene Inhalte löscht.

## 10. Implementierungsreihenfolge nach Freigabe

1. Bedrohungsmodell und Wiederherstellungsentscheidung abschließen.
2. Identitäts- und Geräteschlüsselmodell anhand etablierter Kryptobibliotheken festlegen.
3. Einladungsformat, Token-Lebenszyklus und Freigabeprotokoll spezifizieren.
4. Mitgliedschafts- und Rollenberechtigungen definieren.
5. Signalisierungs-API und minimale Metadaten spezifizieren.
6. Erst danach Datenmodelle und Android-Implementierung anlegen.
