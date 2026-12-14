# PEERfect – Dateifreigaben und Ordnerrechte

**Stand:** 14.12.2026 · **Arbeitsbranch:** `development` · **Application ID:** `de.vold3mort.peerfect`  
**Status:** Produktgrundmodell festgelegt; technische Umsetzung offen.

## 1. Grundprinzipien

- Jeder Nutzer besitzt einen persönlichen, lokalen Dateibereich. Dateien bleiben auf dem Gerät ihres Eigentümers.
- Alles ist standardmäßig privat. Nur ausdrücklich freigegebene Ordner oder Dateien sind sichtbar.
- Freundschaft oder Gruppenmitgliedschaft allein gewährt niemals Zugriff auf persönliche Dateien.
- Freigaben sind unabhängig vom Chatverlauf.
- Ausschließlich direkte, verschlüsselte P2P-Übertragung. Kein Datei-Cloudspeicher, kein Datei-Relay und kein TURN-Fallback.
- Ein Widerruf verhindert zukünftige Zugriffe, kann bereits heruntergeladene Kopien aber nicht zurückholen.

## 2. Freigabekontext

Es gibt zwei einfache Wege:
1. **Personen auswählen:** Zugriff nur für die ausdrücklich ausgewählten Kontakte.
2. **Gruppe auswählen:** Zugriff für die Mitglieder der konkret ausgewählten Gruppe.

„Alle freigeben“ bedeutet ausschließlich alle Personen im ausgewählten Freigabekontext – niemals alle PEERfect-Nutzer.

**Gruppenfreigaben:** Standardmäßig erhalten nur die Gruppenmitglieder Zugriff, die zum Zeitpunkt der Freigabe bereits Mitglied sind. Neu hinzukommende Mitglieder erhalten keinen automatischen Zugriff. Der Eigentümer kann ausdrücklich aktivieren, dass auch künftige Gruppenmitglieder Zugriff erhalten. Verlässt oder verliert eine Person ihre Gruppenmitgliedschaft, endet ihr Zugriff über diese Gruppenfreigabe. Ein separat gewährter persönlicher Zugriff bleibt davon unberührt.

## 3. Vier verständliche Berechtigungen

| Recht | Bedeutung | Standard |
|---|---|---|
| Ansehen | Ordner und Dateiinformationen sehen; Inhalte öffnen, soweit unterstützt | Ein |
| Herunterladen | Datei auf das eigene Gerät übertragen | Ein |
| Hochladen | Eigene Dateien in den freigegebenen Upload-Ordner übertragen | Aus |

Die Rechte werden je Freigabe festgelegt. Der Eigentümer kann sie für Unterordner oder einzelne Dateien anpassen. **Ein Löschrecht für Empfänger existiert grundsätzlich nicht und kann in keiner Freigabe, keinem Gruppenrecht und keiner individuellen Ausnahme aktiviert werden.** Empfänger dürfen Freigaben nicht weiterteilen, keine Rechte verändern und keine weiteren Personen hinzufügen. Gruppenadministratoren erhalten durch ihre Gruppenrolle keinerlei zusätzliche Rechte an persönlichen Dateien. Ausschließlich der Eigentümer darf eigene Originaldateien und Ordner löschen oder in den Papierkorb verschieben.

## 4. Ordnervererbung

- Rechte gelten standardmäßig für den freigegebenen Ordner und alle Unterordner sowie enthaltenen Dateien.
- Neue Inhalte übernehmen die Rechte des übergeordneten Ordners.
- Der Eigentümer kann einzelne Unterordner oder Dateien abweichend konfigurieren.
- Eine Ausnahme darf die übergeordneten Freigabegrenzen nicht umgehen oder ungewollt weitere Personen berechtigen.
- Die Oberfläche kennzeichnet klar: „Vom übergeordneten Ordner übernommen“ oder „Individuell festgelegt“.
- Bestehen mehrere unabhängige Freigabewege, werden sie separat angezeigt und widerrufen. Der Widerruf eines Weges löscht keinen anderen ausdrücklich gewährten Zugang.

## 5. Uploads in fremde Ordner

Wenn Upload erlaubt ist:
1. Der Empfänger wählt Dateien auf seinem Gerät aus.
2. PEERfect überträgt sie direkt und verschlüsselt auf das Gerät des Zielordner-Eigentümers.
3. Die Datei wird als neue Datei im ausgewählten Ordner gespeichert. Der Eigentümer dieses Zielordners wird Eigentümer der gespeicherten Kopie; der Einlieferer wird als Absender angezeigt.
4. Vorhandene Dateien werden niemals stillschweigend überschrieben. Bei Namenskonflikten wird ein neuer Name vorgeschlagen oder eine ausdrückliche Entscheidung verlangt.
5. Ist das Eigentümergerät offline, wartet der Upload und kann später fortgesetzt werden. Es gibt keinen Server-Zwischenspeicher.

## 6. Löschen und Wiederherstellen

- Ohne Löschrecht kann ein Empfänger nur seine lokale Download-Kopie löschen oder die Freigabeansicht ausblenden. Das Original bleibt unverändert.
- Empfänger dürfen niemals Dateien oder Ordner aus dem Originalbereich des Eigentümers löschen. Eine solche Berechtigung wird weder angeboten noch technisch unterstützt.
- Die Löschung wird auf dem Eigentümergerät autorisiert und nach Möglichkeit zunächst in dessen Papierkorb verschoben.
- Der Eigentümer kann Inhalte wiederherstellen oder endgültig löschen.
- Ist das Eigentümergerät offline, bleibt die Löschaktion sichtbar ausstehend. Erfolg wird erst nach tatsächlicher Ausführung gemeldet.
- Das Löschen des Originals entfernt keine bereits heruntergeladenen Kopien auf fremden Geräten.

## 7. Widerruf und Mitgliedschaft

- Der Eigentümer kann eine Freigabe für eine Person oder eine ganze Gruppe widerrufen.
- Der Widerruf beendet zukünftige Zugriffe und neue Downloads über genau diesen Freigabeweg.
- Bei Austritt oder Entfernung aus einer Gruppe endet der Zugriff über die Gruppenfreigabe automatisch.
- Andere ausdrücklich gewährte Freigabewege bleiben bestehen.
- Laufende Übertragungen werden nach verbindlichem Widerruf gestoppt.
- Bereits vollständig heruntergeladene Dateien bleiben auf Empfängergeräten vorhanden; PEERfect erklärt dies beim Widerruf verständlich.

## 8. Direkte Übertragung und Offline-Verhalten

- Dateiinhalt wird ausschließlich über eine direkte, authentisierte SecureSession zwischen berechtigtem Empfängergerät und Eigentümergerät übertragen.
- Discovery und Transport verwenden ausschließlich freigegebene direkte Android-Wege (z. B. NSD/mDNS im selben WLAN, Wi-Fi Direct, Bluetooth RFCOMM oder einen bereits bekannten und direkt erreichbaren Endpunkt).
- Es gibt keine zentrale PEERfect-Infrastruktur und keine fremde Vermittlung: kein Server, Verzeichnis, Signalisierungsdienst, STUN, TURN, Relay, Rendezvous, DHT, Bootstrap oder Cloud-Zwischenspeicher.
- Einladungs- und Verbindungsdaten werden direkt, persönlich oder lokal zwischen den Geräten ausgetauscht (z. B. QR-Code, Link als statisches Einladungspaket oder lokale Geräteerkennung). Ein externer Kanal darf nur zum Teilen eines Einladungspakets dienen, niemals als PEERfect-Transport.
- Ist keine direkte Verbindung möglich oder ein Gerät nicht erreichbar, pausiert der Transfer und wartet auf eine neue direkte Gelegenheit.
- Transfers nutzen verschlüsselte, nummerierte Datenblöcke, Integritätsprüfung und lokal gespeicherten Fortschritt.
- Nach Unterbrechung wird nur der fehlende Teil fortgesetzt, wenn Datei-ID, Version, Transfer-ID und Integritätsdaten unverändert passen und eine neue SecureSession vollständig authentisiert wurde.
- Ändert sich die Quelldatei während des Transfers, werden alte und neue Inhalte nicht vermischt. Es beginnt ein separater Transfer.
- Android-Hintergrundbetrieb benötigt geeignete, sichtbare und systemkonforme Mechanismen. Dauerhafte Erreichbarkeit ausgeschalteter oder vom Betriebssystem beendeter Geräte wird nicht versprochen.

## 9. Konflikte und Nachvollziehbarkeit

- Uploads überschreiben niemals automatisch bestehende Dateien.
- Neue Versionen werden getrennt angelegt oder nach ausdrücklicher Bestätigung des Eigentümers ersetzt.
- Dateiaktionen zeigen Dateiname, Größe, Status, Absender und Zeitpunkt.
- Eigentümer sehen relevante Freigabeänderungen, Uploads und Löschaktionen.
- Protokolle enthalten nur notwendige Metadaten, keine zentral gespeicherten Dateiinhalte.
- Dateioperationen benötigen eindeutige Operationskennungen und müssen doppelte Netzwerkereignisse sicher abfangen.

## 10. Zielbild der Oberfläche

**Freigabe erstellen:** Ordner/Datei wählen → Personen oder konkrete Gruppe wählen → Ansehen/Herunterladen/Hochladen/Löschen einstellen → bestätigen.

**Freigaben verwalten:** Zugriffsberechtigte Personen und Gruppen anzeigen, übernommene und individuelle Rechte unterscheiden, ändern oder widerrufen. Bei Gruppenfreigaben klar anzeigen, ob künftige Gruppenmitglieder eingeschlossen sind.

**Dateibereiche:** „Meine Dateien“, „Für mich freigegeben“, „Übertragungen“ (laufend/pausiert/abgeschlossen) und „Papierkorb“.

## 11. Sicherheitsanforderungen

- Rechte werden am Eigentümergerät geprüft und kryptografisch an Empfängergerät, Freigabe, Datei und Rechteumfang gebunden.
- Clients dürfen sich Rechte nicht selbst zuschreiben; Dateioperationen benötigen eine Autorisierung des Eigentümers.
- Zugriffsnachweise müssen begrenzt, widerrufbar und gerätegebunden sein.
- Gruppenmitgliedschaft ist kein Datei-Zugriffstoken.
- Kein zentraler Server darf Dateiinhalte entschlüsseln oder speichern.
- Ein gesperrtes/verlorenes Gerät darf keine neuen Zugriffe erhalten; exportierte Kopien bleiben außerhalb der Fernkontrolle.

## 12. Noch offene technische Entscheidungen

1. Android-System-APIs und direkte Socket-/TLS-Transportkompatibilität für SecureSession prüfen.
2. Protokoll für Freigabe-Metadaten, Gerätebindung, Widerruf und Operationskennungen.
3. Android-Speicherstrategie und Zugriff auf lokale Dateien.
4. Papierkorb und Wiederherstellung auf dem Eigentümergerät.
5. Transfer-Wiederaufnahme bei Dateiänderung, Gerätewechsel oder Widerruf.
6. UI-Details für Mehrfachauswahl, Vorschau, Sortierung und Dateiinformationen.

## 13. Verbindlicher Produktstand

**Festgelegt:** Persönliche lokale Dateibereiche; privat als Standard; Freigabe an ausgewählte Personen oder eine konkrete Gruppe; keine automatische Berechtigung durch Gruppenmitgliedschaft; keine automatische Aufnahme künftiger Gruppenmitglieder; drei Empfängerrechte: Ansehen und Herunterladen standardmäßig an, Hochladen standardmäßig aus; keinerlei Löschrecht für Empfänger; Ordnervererbung mit kontrollierten Ausnahmen; kein Weiterteilen fremder Freigaben; Upload als neue Datei auf dem Gerät des Zielordner-Eigentümers; kein stilles Überschreiben; Löschrecht für Empfänger existiert grundsätzlich nicht; Widerruf stoppt künftige Zugriffe, nicht bereits gespeicherte Kopien; ausschließlich direkte verschlüsselte P2P-Transfers ohne jegliche zentrale oder fremde Vermittlungsinfrastruktur; Offline-Geräte führen zu wartenden Transfers.

**Noch nicht umgesetzt:** Keine App-Dateien, Datenmodelle, Builds oder GitHub Actions. Dieses Dokument ist die Produkt- und Architekturvorgabe für die spätere Implementierung.


## Verbindliche Architekturergänzung vom 14.12.2026 – ausschließlich App-zu-App

Die bisherige Erwähnung eines Signalisierungsdienstes und STUN-Dienstes wird durch die neue Vorgabe des Nutzers ersetzt: **Auch Dateiübertragungen dürfen ausschließlich direkt zwischen den beteiligten PEERfect-Apps stattfinden.**

- Kein zentraler PEERfect-Server, kein Signalisierungsdienst, kein STUN-/TURN-Dienst, kein Relay und kein Cloud-Zwischenspeicher.
- Netzwerkparameter und Verbindungsinformationen müssen ohne zentrale Vermittlungsinfrastruktur zwischen den Geräten ausgetauscht werden. Mögliche Wege (z. B. QR-Code, lokale Netzwerk-Erkennung oder manuell geteilte Verbindungsdaten) sind noch zu prüfen.
- Dateien werden nur bei einer tatsächlich aufgebauten direkten Verbindung übertragen.
- Ist keine direkte Verbindung möglich oder ein Gerät offline, bleibt der Transfer pausiert bzw. ausstehend. Es gibt keinen automatischen Umweg.
- Die App soll mit einer verständlichen Diagnose mögliche Ursachen und lokale Lösungsschritte anbieten, ohne dafür einen Vermittlungsdienst einzuschalten.

**Status:** Ausschließlich direkte Übertragung ohne jegliche zentrale oder fremde Vermittlung verbindlich; konkretes Verbindungs- und Handshake-Protokoll offen.
