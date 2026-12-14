# PEERfect – Sicherheit und Privatsphäre der Einzelchats

**Stand:** 14.12.2026  
**Status:** Produktkonzept / Sicherheitsanforderungen; technische Prüfung und Freigabe vor Implementierung offen.

## 1. Verbindliche Architekturgrenzen

- Einzelchats sind Ende-zu-Ende-verschlüsselt.
- Kommunikation erfolgt ausschließlich direkt zwischen PEERfect-Apps/Geräten.
- Keine zentrale Nachrichtenablage, kein PEERfect-Signalisierungsserver, kein Cloud-Backup und kein Relay.
- Nachrichten, Entwürfe und ausstehende Nachrichten bleiben lokal auf dem Gerät des Absenders, bis eine direkte Übertragung gelingt.
- Bei Nichterreichbarkeit bleibt eine Nachricht lokal ausstehend. Die App darf keine Zustellung vortäuschen.
- NAT, CGNAT, Firewalls, wechselnde IP-Adressen und Android-Hintergrundgrenzen können direkte Verbindungen verhindern. Da Nichterreichbarkeit keinen Offline-Zustand beweist, verwendet PEERfect ausschließlich „Unbekannt“ statt eines Offline-Status.
- Bereits zugestellte oder vom Empfänger gespeicherte Inhalte können nicht zuverlässig durch den Absender fern-gelöscht werden.

## 2. Verschlüsselung und Identitätsprüfung

- Für jede Unterhaltung wird eine authentisierte Ende-zu-Ende-Verschlüsselung mit etablierten, geprüften Bibliotheken vorgesehen; keine selbst entwickelte Kryptografie.
- Geräte besitzen eigene kryptografische Identitäten und Schlüssel. Nachrichten müssen an die bestätigte Geräte-/Kontaktidentität gebunden sein.
- Schlüssel-Fingerprints bzw. Sicherheitsnummern sollen in einer verständlichen Sicherheitsansicht vergleichbar sein, besonders nach Gerätewechsel oder Schlüsseländerung.
- Schlüsselwechsel, neues Gerät, Gerätewiderruf und Wiederherstellung müssen sichtbar und nachvollziehbar behandelt werden.
- Alte Schlüssel dürfen nicht stillschweigend durch neue ersetzt werden. Bei unerwartetem Schlüsselwechsel wird gewarnt und die Zustellung sensibler Nachrichten kann bis zur Bestätigung angehalten werden.
- Konkretes Protokoll, Bibliothek, Ratchet-/Gruppenschlüsselverfahren und Multi-Device-Synchronisierung benötigen eine gesonderte technische Sicherheitsprüfung.

## 3. Nachrichtenstatus und Lesebestätigungen

Vorgesehene Status:
- **Ausstehend (Sanduhr):** Nachricht liegt verschlüsselt im lokalen Ausgangsspeicher und wartet auf eine direkte Verbindung.
- **Wird gesendet:** Direkte Übertragung läuft.
- **Zugestellt:** Empfängergerät hat den vollständigen Empfang kryptografisch bestätigt.
- **Gelesen:** Empfänger hat die Nachricht im Chat geöffnet und eine Lesebestätigung ist aktiviert.
- **Unbekannt:** Der Zustand kann technisch nicht sicher festgestellt werden; insbesondere ist ein fehlgeschlagener Direktversuch kein Beweis für Offline.

Lesebestätigungen:
- Als private Einstellung pro Nutzer ein-/ausschaltbar.
- Wenn deaktiviert, wird keine Lesebestätigung an den Absender übermittelt.
- Die Oberfläche darf „zugestellt“ und „gelesen“ nicht verwechseln.
- Ob Lesebestätigungen zusätzlich pro Kontakt steuerbar sein sollen, bleibt offen.

## 4. Regelmäßige Onlineabfrage und Pending-Warteschlange

Der Nutzer möchte eine regelmäßige Erreichbarkeitsprüfung **aller bestätigten Kontakte**, nicht nur bei ausstehenden Nachrichten. Das Prüfintervall soll auswählbar sein, z. B. 10 Sekunden, 30 Sekunden, 1 Minute, 5 Minuten oder eine eigene Zeit.

- Die Onlineabfrage ist unabhängig von der Pending-Nachrichtenwarteschlange.
- Pending-Nachrichten werden zusätzlich bei passenden Verbindungsgelegenheiten erneut übertragen.
- Eine bestätigte direkte Verbindung kann Erreichbarkeit belegen. Ein fehlgeschlagener Versuch beweist nicht, dass der Kontakt offline ist.
- Statuswerte: **Online**, **Beschäftigt** und **Unbekannt**. Einen Status „Offline“ gibt es nicht.
- „Online“ und „Beschäftigt“ setzen eine frische, authentisierte Ping-Antwort voraus. Beschäftigt verhindert die Ping-Antwort nicht.
- „Unbekannt“ wird angezeigt, wenn keine frische, verlässliche Antwort vorliegt, etwa durch NAT/CGNAT, Firewall, VPN, wechselnde Netzadresse, fehlende direkte Route, Hintergrundbeschränkung oder Timeout.
- „Als Offline anzeigen“ bleibt als Privatsphäre-Einstellung erhalten, zeigt nach außen jedoch ausschließlich „Unbekannt“ und verbirgt den tatsächlichen Status sowie Zuletzt-online-/Aktivitätshinweise.
- Prüfintervalle sind Nutzerpräferenz, aber keine Garantie für exakt getaktete Hintergrundausführung. Android kann Hintergrundaktivität verzögern oder begrenzen.
- Akku-, Datenverbrauch und Netzbelastung müssen berücksichtigt werden. Bei Energiesparmodus, schlechtem Netz oder Android-Beschränkungen kann PEERfect die Prüfungen drosseln und den tatsächlichen Aktualisierungszeitpunkt transparent anzeigen.
- Keine externe Infrastruktur darf für Statusabfrage, Push, Vermittlung oder Zwischenspeicherung eingeführt werden.

## 5. Löschen und Aufbewahrung

- **Lokal löschen:** Entfernt die Nachricht nur aus dem eigenen Chat bzw. vom eigenen Gerät.
- **Für beide löschen:** Darf nur angeboten werden, wenn klar erklärt wird, dass bereits gelesene, kopierte, exportierte, fotografierte oder anderweitig gespeicherte Inhalte nicht zurückgeholt werden können. Eine Löschanforderung kann ein nicht erreichbares Gerät nicht sofort erreichen.
- Keine Behauptung, eine Nachricht sei beim Empfänger sicher gelöscht, solange dessen Gerät dies nicht direkt bestätigt hat.
- Eine mögliche Rückruf-/Löschfrist und das Verhalten bei ausstehenden Nachrichten sind noch festzulegen.
- Entwürfe und ausstehende Nachrichten können lokal vom Absender gelöscht werden, bevor sie zugestellt wurden.
- Keine zentrale Nachrichtenhistorie oder Cloud-Sicherung.

## 6. Blockieren und Melden

- Blockieren ist eine lokale, bewusst steuerbare Kontakt-Sicherheitsfunktion und unabhängig von Stummschalten oder Präsenzstatus.
- Blockierte Kontakte können keine neuen Chatnachrichten oder Anrufe zustellen; bereits lokal vorhandene Inhalte werden nicht automatisch gelöscht.
- Bei rein dezentraler Kommunikation kann eine Blockierung auf anderen Geräten nur dann zuverlässig durchgesetzt werden, wenn die Blockinformation über die beteiligten Geräte bekannt ist. Das genaue Widerrufs-/Synchronisationsmodell muss technisch gelöst werden.
- Melden muss transparent erklären, welche Inhalte/Metadaten der Nutzer freiwillig in einen Bericht aufnimmt. Es darf keine heimliche Übermittlung an PEERfect geben.
- Da kein PEERfect-Meldeserver vorgesehen ist, muss der Empfänger eines Berichts vom Nutzer bewusst gewählt werden (z. B. lokales Exportpaket zur Weitergabe). Ein zentraler Moderationsdienst ist nicht Teil der Architektur.

## 7. Weiterleiten, Kopieren und Screenshots

- Nutzer dürfen Inhalte bewusst kopieren oder weiterleiten; die App soll dabei keine privaten Inhalte automatisch an Dritte übertragen.
- Weiterleitungen sollen als weitergeleitet gekennzeichnet werden und nicht den Eindruck erwecken, der ursprüngliche Absender habe die neue Nachricht selbst geschrieben.
- Ein optionaler Hinweis bei Screenshots kann geprüft werden, darf aber nicht als zuverlässiger Screenshot-Schutz beworben werden. Android und externe Geräte können Bildschirmaufnahmen/Fotografien nicht in jedem Fall verhindern.
- Keine unsichtbaren Wasserzeichen oder heimliche Empfängerüberwachung.

## 8. Anhänge und lokale Chatdaten

- Anhänge werden vor Übertragung verschlüsselt und Integrität sowie Absender-/Empfängerbindung werden geprüft.
- Vorschauen dürfen keine Inhalte auf Sperrbildschirm oder in Benachrichtigungen offenlegen, sofern der Nutzer dies nicht ausdrücklich erlaubt.
- Lokale Chatdaten und Schlüsselmaterial sind angemessen durch Android Keystore und gerätegeschützte Speicherung abzusichern; konkrete Umsetzung hängt von der gewählten Kryptobibliothek ab.
- Export, lokale Sicherung und Wiederherstellung müssen explizit und verständlich sein. Kein stilles Cloud-Backup.

## 9. Geplante Grundeinstellungen

- Lesebestätigungen: ein/aus.
- Nachrichtenvorschau in Benachrichtigungen: keine / Absender und Chat / vollständiger Text.
- Onlineabfrage: Intervall auswählen; eigene Zeit ermöglichen.
- Blockierte Kontakte verwalten.
- Lokale Chatdaten löschen.
- Sicherheitsansicht mit Geräte-/Schlüssel-Fingerprint und Warnung bei Schlüsselwechsel.

## 10. Vor Implementierung zwingend zu klären

1. Welche geprüfte E2EE-Bibliothek und welches Protokoll funktionieren für Android ohne zentrale Signalisierung?
2. Wie werden Erstkontakt, Schlüsselverifikation, Schlüsselwechsel, Widerruf und Multi-Device rein direkt umgesetzt?
3. Wie kann ein Empfänger eine Zustell- oder Lesebestätigung direkt und authentisch zurücksenden?
4. Wie wird die Pending-Warteschlange dauerhaft, verschlüsselt und absturzsicher gespeichert?
5. Welche Android-Hintergrundmechanismen sind tatsächlich zulässig und zuverlässig genug für auswählbare Onlineabfrage?
6. Wie werden ausschließlich „Online“, „Beschäftigt“ und „Unbekannt“ technisch sauber dargestellt, ohne aus Nichterreichbarkeit einen Offline-Status abzuleiten?
7. Wie funktionieren Blockieren, Melden und Löschanforderungen ohne zentrale Durchsetzung?
8. Welche Datenschutz- und Missbrauchsrisiken entstehen durch häufige Kontaktprüfungen, und wie werden Akkuverbrauch und Netzlast begrenzt?

**Wichtig:** Das Dokument beschreibt Produktziele und Sicherheitsanforderungen, keine bereits implementierte oder technisch bewiesene Lösung. Keine App-Implementierung, Builds oder GitHub Actions wurden gestartet.
