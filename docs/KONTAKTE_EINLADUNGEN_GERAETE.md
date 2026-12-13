# PEERfect – Kontakte, Einladungen und Gerätewiederherstellung

**Stand:** 14.12.2026  
**Status:** Produktkonzept als Arbeitsgrundlage; kryptografische Details und Implementierung noch zu prüfen  
**Arbeitsbranch:** `development`  
**Android Application ID:** `de.vold3mort.peerfect`

## 1. Leitplanken

- Bei der Registrierung bleibt ausschließlich ein innerhalb von PEERfect eindeutiger Anzeigename verpflichtend.
- Anzeigename darf Klarname oder Nickname sein. Profilbild und weitere Angaben bleiben freiwillig.
- Keine Pflicht-Telefonnummer, E-Mail-Adresse, Anschrift oder Klarnamenprüfung.
- Es gibt kein frei browsbares Nutzerverzeichnis. Nutzer können gezielt nach einem Namen suchen.
- Technische Nutzer- und Gerätekennungen sowie kryptografische Schlüssel bleiben im Hintergrund.
- Eine Einladung darf niemals stillschweigend Zugriff auf private Chats, persönliche Dateien oder andere Gruppen erteilen.
- Ende-zu-Ende-Verschlüsselung bleibt verbindlich. Signalisierungsdienste erhalten keine Chat- oder Dateiklartexte.

## 2. Kontakte finden und Freundschaftsanfragen

1. Nutzer sucht gezielt nach einem eindeutigen PEERfect-Anzeigenamen.
2. Suchergebnisse zeigen nur die für die Zuordnung notwendigen Angaben: Anzeigename und – falls vorhanden – Profilbild. Keine E-Mail, Telefonnummer oder privaten Profildaten.
3. Nutzer kann eine Freundschaftsanfrage senden. Eine Anfrage ist noch keine Freundschaft und öffnet keinen Chat.
4. Empfänger kann annehmen oder ablehnen. Erst nach Annahme wird die Verbindung als Kontakt aktiviert.
5. Bei Annahme ordnet der Empfänger den Kontakt in seiner eigenen Liste als **„Freund“** oder **„Familie“** ein. Diese Kategorie ist privat und kann bei beiden Seiten unterschiedlich sein.
6. Blockieren muss jederzeit möglich sein. Eine blockierte Person kann keine neuen Freundschaftsanfragen oder Einladungen an den blockierenden Nutzer zustellen.
7. Doppelte bzw. parallele offene Anfragen zwischen denselben Konten werden zusammengeführt oder verhindert. Der Nutzer sieht einen verständlichen Status statt mehrfacher Anfragen.

**Offen für spätere Detailentscheidung:** Regeln für Teilnamenssuche, Namenswechsel, reservierte Namen, Suchrate und Missbrauchsschutz. Die Suche soll keine vollständige Mitgliederliste oder massenhafte Enumeration ermöglichen.

## 3. Zwei klar getrennte Einladungsarten

### 3.1 Persönliche Kontakteinladung

- Kann von jedem Mitglied erstellt und geteilt werden, beispielsweise als QR-Code oder Link.
- Öffnen des Links zeigt den einladenden Anzeigenamen und löst höchstens eine Freundschaftsanfrage aus.
- Die Empfängerseite muss die Anfrage weiterhin selbst annehmen. Linkbesitz allein macht niemanden zum Kontakt.
- Die Einladung gewährt keinen automatischen Gruppenbeitritt und keine Datei- oder Chatfreigabe.
- Alternativ bleibt die direkte Suche nach dem eindeutigen Namen jederzeit möglich.

### 3.2 Gruppeneinladung

- Kann entsprechend den Gruppenrechten vom Gruppeninhaber, Administratoren oder – wenn freigegeben – allen Mitgliedern erstellt werden.
- Nach Öffnen sieht die eingeladene Person eine verständliche Gruppen-Vorschau und kann bewusst **„Gruppe beitreten“** wählen.
- Nach dieser bewussten Aktion wird sie direkt Mitglied. Es gibt keine zusätzliche Annahmerunde durch den Gruppeninhaber.
- Eine direkte Einladung durch ein berechtigtes Mitglied fügt den Empfänger entsprechend der bereits bestätigten Gruppenregel unmittelbar hinzu; die Benachrichtigung muss klar zeigen, wer eingeladen hat und welcher Gruppe der Beitritt gilt.
- Gruppenbeitritt öffnet keine persönlichen Dateibereiche. Dateifreigaben bleiben separat und ausschließlich durch den jeweiligen Eigentümer kontrolliert.
- Private Gruppen erscheinen weiterhin nicht in der öffentlichen Suche.

## 4. Schutz von Einladungslinks und QR-Codes

Empfohlenes Grundmodell:

- Kryptografisch zufällige, ausreichend starke Einladungs-Tokens (mindestens 256 Bit Zufall).
- Serverseitig möglichst nur ein sicherer Token-Hash; der vollständige Token wird nicht in Klartext protokolliert.
- Token ist an genau einen Zweck gebunden: persönliche Kontaktanfrage oder Beitritt zu einer bestimmten Gruppe.
- Standardmäßig zeitlich begrenzt (Empfehlung: sieben Tage), jederzeit vom Ersteller widerrufbar.
- Persönliche Kontakteinladung löst nur eine Anfrage aus und kann nicht als Gruppenberechtigung verwendet werden.
- Gruppeneinladungen sind standardmäßig einmalig. Wenn der Ersteller eine teilbare Mehrfach-Einladung möchte, kann er bewusst eine begrenzte Nutzung und Ablaufzeit festlegen.
- Widerruf, Ablauf oder ausgeschöpfte Nutzung machen den Token unbrauchbar.
- Wiederholte Einlösung darf keine doppelten Mitgliedschaften oder mehrfachen Seiteneffekte erzeugen.
- Einladungsdaten enthalten keine dauerhaften Berechtigungen außerhalb des festgelegten Ziels.

Die genaue Standardlaufzeit und die optionale Mehrfachverwendung sind Produktvorschläge und vor Implementierung abschließend zu bestätigen.

## 5. Geräteidentität und neues Gerät

Jede Installation erhält eine eigene interne Geräte-ID und ein eigenes kryptografisches Geräteschlüsselpaar. Private Geräteschlüssel bleiben auf dem jeweiligen Gerät und werden mit Android-Sicherheitsfunktionen geschützt.

**Empfohlener Wechsel, wenn das alte Gerät noch verfügbar ist:**

1. Auf dem neuen Gerät PEERfect installieren und „Vorhandenes Konto auf diesem Gerät nutzen“ wählen.
2. Das neue Gerät zeigt einen kurzlebigen QR-Code mit einer einmaligen Kopplungs-Challenge.
3. Der Nutzer scannt ihn mit einem bereits vertrauenswürdigen Gerät.
4. Beide Geräte prüfen die Verbindung kryptografisch. Das alte Gerät zeigt verständlich an, welches neue Gerät hinzugefügt werden soll.
5. Der Nutzer bestätigt auf dem alten Gerät.
6. Das neue Gerät erzeugt eigene Schlüssel. Das bestehende vertrauenswürdige Gerät autorisiert den neuen öffentlichen Geräteschlüssel.
7. Die Gerätebindung wird den anderen eigenen Geräten angezeigt. Der Nutzer kann das neue Gerät jederzeit wieder entfernen.

Es werden keine privaten Geräteschlüssel ungeschützt kopiert. Der QR-Code ist nur für diese Kopplung, nur kurz gültig und nach erfolgreicher Verwendung ungültig.

## 6. Geräteübersicht und Verlust

In den Einstellungen gibt es eine leicht verständliche Seite **„Meine Geräte“**:

- Anzeigename des Geräts, Gerätetyp und letzter erfolgreicher Kontakt.
- Aktuelles Gerät eindeutig markieren.
- Neues Gerät hinzufügen.
- Gerät entfernen bzw. als verloren melden.
- Sicherheitsmeldung bei neu hinzugefügten Geräten.

Wird ein Gerät entfernt oder als verloren gemeldet:

- Seine Geräteberechtigung und zukünftige Sitzungen werden widerrufen.
- Es darf keine neuen Nachrichten- oder Dateischlüssel bzw. neuen Freigaben erhalten.
- Wo nötig, werden Schlüssel für zukünftige Kommunikation erneuert. Bei Gruppen muss der E2EE-Schlüsselwechsel so erfolgen, dass das entfernte Gerät keine zukünftigen Gruppeninhalte entschlüsseln kann.
- Andere eigene Geräte zeigen die Änderung an.
- Bereits auf dem verlorenen Gerät gespeicherte oder zuvor entschlüsselte Inhalte können nicht zuverlässig fern gelöscht werden. Das muss transparent erklärt werden.

## 7. Wiederherstellung, wenn kein vertrauenswürdiges Gerät mehr vorhanden ist

Ohne Telefonnummer, E-Mail-Adresse oder einen anderen unabhängigen Identitätsnachweis kann PEERfect nicht sicher erkennen, wer der rechtmäßige Kontoinhaber ist. Ein Wiederherstellungsweg muss daher vor dem Verlust vorbereitet werden.

**Empfehlung: freiwilliges Wiederherstellungspaket**

- Nach der Registrierung kann PEERfect einmalig anbieten, ein persönliches Wiederherstellungspaket einzurichten.
- Das Paket enthält die nötigen verschlüsselten Kontowiederherstellungsdaten und einen starken Wiederherstellungsschlüssel bzw. eine standardisierte Wiederherstellungsphrase.
- Es wird lokal erzeugt und dem Nutzer zum sicheren Aufbewahren angeboten, z. B. als verschlüsselte Datei plus Wiederherstellungsphrase oder als geeignetes Offline-Paket.
- Der Nutzer soll es nicht an PEERfect oder andere Personen senden müssen. Kein privater Wiederherstellungsschlüssel wird an den Signalisierungsdienst übermittelt.
- Die Wiederherstellung wird mit etablierten, geprüften Verfahren umgesetzt; keine selbst entwickelte Kryptografie. Schlüsselableitung und Verschlüsselung werden vor Implementierung durch ein Sicherheitsreview festgelegt.
- Nach erfolgreicher Wiederherstellung wird ein neues Gerät mit neuen Geräteschlüsseln registriert. Alte, nicht mehr verfügbare Geräte können widerrufen werden.
- Das Wiederherstellungspaket muss regelmäßig erneuert werden können, wenn sich sicherheitsrelevante Kontoschlüssel ändern.

**Wichtige Grenze:** Wer alle vertrauenswürdigen Geräte verliert und kein gültiges Wiederherstellungspaket besitzt, kann nicht sicher als bisheriger Kontoinhaber authentifiziert werden. In diesem Fall muss ein neues PEERfect-Konto erstellt werden. Eine Hintertür über Support, Anzeigenamen, Gruppenmitglieder oder einen ungeschützten Server-Reset wird ausdrücklich nicht eingebaut.

Die Wiederherstellung ist freiwillig und keine zusätzliche Pflichtangabe bei der Registrierung. Die App muss aber verständlich darauf hinweisen, dass ohne vorbereitete Wiederherstellung alle Geräte verloren gehen können und der Zugang dann nicht wiederherstellbar ist.

## 8. Datenschutz und minimale Serverdaten

- Öffentliche Namenssuche benötigt eine Zuordnung des eindeutigen Anzeigenamens zu einem internen Konto. Die Suchschnittstelle muss gegen automatisiertes massenhaftes Auslesen geschützt werden.
- Der Signalisierungsdienst verarbeitet nur die für Zustellung, Geräteerreichbarkeit, Einladungsprüfung und Verbindungsaufbau erforderlichen Metadaten.
- Keine Chattexte, Dateiinhalte oder privaten Schlüssel auf dem Signalisierungsdienst.
- Keine öffentliche Geräteübersicht oder private Kontaktlisten.
- Einladungs-Tokens und Geräte-Sitzungsdaten werden nur so lange wie notwendig gespeichert und nach Ablauf/Widerruf unbrauchbar gemacht.
- Vor Implementierung wird eine konkrete Datenfluss- und Aufbewahrungsübersicht erstellt. Vollständige Anonymität gegenüber Server- und Netzwerkinfrastruktur wird nicht behauptet.

## 9. Geplante UI – bewusst einfach

- **Kontakte:** „Kontakt suchen“, „Anfragen“, „Kontakte“, persönliche Kategorie „Freund/Familie“.
- **Einladen:** zwei klare Aktionen „Kontakt einladen“ und „In Gruppe einladen“.
- **Sicherheit:** „Meine Geräte“, „Neues Gerät hinzufügen“, „Gerät entfernen“, „Wiederherstellung sichern“.
- Keine Schlüsselbegriffe, kryptografischen IDs oder komplizierten Sicherheitsdialoge im normalen Ablauf.
- Kritische Aktionen erhalten eine klare Bestätigung und eine verständliche Erklärung der Folgen.

## 10. Offene technische Prüfungen vor Implementierung

1. Geeignete Android-Keystore- und Kryptobibliotheken für Geräteidentität, Signaturen, Schlüsselrotation und sichere Wiederherstellung auswählen.
2. Festlegen, ob das Wiederherstellungspaket eine verschlüsselte Kontoschlüssel-Sicherung enthält und wie Änderungen daran versioniert werden.
3. Tokenformat, Ablauf, Widerruf und Mehrfachverwendung der Einladungen endgültig spezifizieren.
4. Namenssuche gegen Enumeration und Missbrauch absichern, ohne ein öffentliches Nutzerverzeichnis zu schaffen.
5. Gerätewiderruf und E2EE-Schlüsselwechsel für Einzel- und Gruppenchats technisch ausarbeiten.
6. Datenfluss, Metadaten und Aufbewahrungsfristen des Signalisierungsdienstes dokumentieren.
7. Sicherheitsreview und Wiederherstellungstests mit Verlust-/Angriffsszenarien durchführen.

**Status:** Produktabläufe als Entwurf ausgearbeitet. Bereits bestätigte Vorgaben (eindeutiger Pflichtname, pseudonyme Profile, gezielte Namenssuche, Annahme/Ablehnung von Freundschaftsanfragen, private Kontaktkategorien, Einladungen durch normale Mitglieder und direkter Gruppenbeitritt nach bewusster Einladung/Beitritt) bleiben unverändert. Technische Kryptografie, Token-Details und endgültige Wiederherstellungs-UX sind noch nicht implementiert oder abschließend freigegeben.


## Verbindliche Ergänzung vom 14.12.2026 – vollständige Unsichtbarkeit und Suchsperre

Der Nutzer hat ausdrücklich festgelegt: **„Unsichtbar ist unsichtbar.“** Die Profil-Sichtbarkeit **„Für niemanden sichtbar“** ist eine maßgebliche Datenschutz- und Sicherheitsregel und darf nicht durch andere Such- oder Einladungswege umgangen werden.

- Das Konto erscheint für andere Nutzer nicht in der Namenssuche – auch nicht bei Eingabe des vollständigen, eindeutigen PEERfect-Anzeigenamens.
- Es darf über keine alternative Suchvariante, Kontaktfindung oder öffentliche Profilansicht neu auffindbar sein.
- Es werden keine neuen Freundschaftsanfragen über die Suche ermöglicht.
- Bereits bestätigte Kontakte bleiben in den jeweiligen privaten Kontaktlisten erhalten. Die Unsichtbarkeit löscht keine bestehenden Freundschaften.
- Gruppen- und Einladungsfunktionen dürfen die Suchsperre nicht als Hintertür umgehen. Bestehende Mitgliedschaften bleiben von der Suchsperre unberührt; neue Kontaktaufnahme darf nicht über eine alternative Auffindbarkeit erzwungen werden.
- Die Einstellung muss serverseitig bei jeder Suchanfrage und jedem Auffindbarkeits-Endpunkt verbindlich durchgesetzt werden, nicht nur durch Ausblenden in der Oberfläche.
- Die Implementierung muss Tests für exakte Namenssuche, Teilnamenssuche, alternative Suchwege und direkte Profilauflösung enthalten. Ein nicht sichtbares Konto darf keine Treffer- oder Existenzinformationen preisgeben.

Diese Regel hat Vorrang vor der allgemeinen Funktion der gezielten Namenssuche. Technische Ausnahmen oder ein versteckter Suchzugang sind nicht vorgesehen.


## Verbindliche Ergänzung vom 14.12.2026 – persönliche Einladungslinks und QR-Codes ohne zentrale Vermittlung

Die bisherige Planung mit gezielter Namenssuche, zentraler Kontozuordnung und Signalisierungsdienst wird durch das dezentrale App-zu-App-Zielbild ersetzt.

- Es gibt keine globale PEERfect-Namenssuche und kein öffentliches Nutzerverzeichnis.
- Jeder Nutzer kann einen persönlichen Sichtbarkeits-/Kontakteinladungslink erzeugen und über einen selbst gewählten Weg teilen (z. B. E-Mail oder Messenger).
- Derselbe Einladungsinhalt kann alternativ als QR-Code angezeigt und direkt gescannt werden.
- Link und QR-Code sind zwei Darstellungen derselben Einladung.
- Das Öffnen oder Weiterleiten des Links/QR-Codes erzeugt niemals automatisch eine Freundschaft. Der Empfänger erhält höchstens eine Kontaktanfrage und muss sie ausdrücklich annehmen oder ablehnen.
- Auch ein weitergeleiteter Link darf keine automatische Aufnahme auslösen. Der Empfänger behält die Entscheidungshoheit.
- Einladungen sollen vom Ersteller widerrufen und bei Bedarf neu erzeugt werden können. Ablaufzeit, Tokenformat und Wiederverwendung sind noch zu spezifizieren.
- Die Einladung darf keine privaten Chats, Dateien oder Gruppenberechtigungen öffnen.
- „Für niemanden sichtbar“ bleibt eine strikte Sperre allgemeiner Auffindbarkeit. Wie eine Person trotz dieser Einstellung einen einzelnen, bewusst freigegebenen Einladungstoken bereitstellen kann, muss technisch und begrifflich getrennt spezifiziert werden.

**Keine zentrale Vermittlung:** Kontaktanfragen, Annahme/Ablehnung und anschließende Kommunikation müssen direkt zwischen den Apps ausgetauscht werden. Kein PEERfect-Server, keine zentrale Signalisierung, kein Relay und kein Zwischenspeicher. Wenn das Zielgerät nicht direkt erreichbar ist, bleibt die Anfrage ausstehend bzw. kann nicht zugestellt werden; eine Zustellung über einen Drittserver ist ausgeschlossen.

**Technisch offen:** Ein geteilter Link kann statisch Kontaktinformationen bzw. einen Einladungstoken enthalten, aber eine direkte App-zu-App-Verbindung benötigt zusätzlich einen Weg zum Austausch aktueller Netzwerkparameter und kryptografischer Handshakes. Zu prüfen sind manuelle bzw. QR-basierte Verbindungsdaten, lokale Netzwerkverfahren und direkte Internetverbindungen ohne Vermittlungsdienst. Es darf keine technische Funktion als garantiert dargestellt werden, bevor sie auf Android praktisch nachgewiesen wurde.

**Status:** Produktentscheidung für Link/QR und ausdrückliche Empfängerbestätigung abgeschlossen; rein dezentrale Zustellung, Token- und Verbindungsprotokoll noch offen.


## Verbindliche Ergänzung vom 14.12.2026 – drei gleichberechtigte Kontaktwege

Der Nutzer hat festgelegt, dass PEERfect alle drei folgenden Möglichkeiten zum Hinzufügen eines Kontakts anbieten soll. Sie stehen gleichberechtigt zur Wahl; der Nutzer entscheidet je nach Situation selbst.

1. **QR-Code – persönlicher Kontakt vor Ort:** Eine Person zeigt ihren persönlichen Kontakteinladungs-QR-Code, die andere scannt ihn. Der QR-Code überträgt die für die Einladung und den kryptografischen Erstkontakt benötigten Daten. Das Scannen allein begründet keine Freundschaft. Die empfangende Person prüft die angezeigte Kontaktanfrage und nimmt sie ausdrücklich an oder lehnt sie ab.
2. **Einladungslink – Kontakt auf Distanz:** Ein persönlicher Kontakteinladungslink kann über einen selbst gewählten externen Kanal geteilt werden, beispielsweise E-Mail oder einen anderen Messenger. Beim Öffnen zeigt PEERfect die Kontaktanfrage; auch hier entsteht eine Freundschaft ausschließlich nach ausdrücklicher Annahme. Der externe Kanal dient nur dem Teilen des Einladungspakets, niemals als PEERfect-Nachrichten-, Datei- oder Relay-Dienst.
3. **Lokale Geräteerkennung – Geräte in der Nähe:** PEERfect kann nach anderen PEERfect-Geräten in der lokalen Umgebung suchen, beispielsweise im selben WLAN oder – sofern Android-Gerät, Berechtigungen und Implementierung es zulassen – über Bluetooth/Nearby-Verfahren. Der Nutzer wählt das gewünschte Gerät aus. Beide Seiten müssen den Kontakt-/Kopplungsvorgang bewusst bestätigen; bloße Sichtbarkeit in der Gerätesuche erzeugt keine Freundschaft.

**Gemeinsame Sicherheits- und Architekturregeln:**
- Alle drei Wege sind nur alternative Wege zum Anbahnen eines Kontakts. Für jeden Weg gelten dieselbe kryptografische Identitätsprüfung und dieselbe ausdrückliche Annahme/Ablehnung.
- Keine automatische Freundschaft, keine automatische Gruppenmitgliedschaft und keine Freigabe privater Chats oder Dateien.
- Keine PEERfect-Zentralserver, kein zentrales Verzeichnis, keine zentrale Signalisierung, kein TURN-/Relay-Dienst und kein Cloud-Zwischenspeicher.
- Nach dem Austausch der notwendigen Einladungs- und Verbindungsdaten versuchen die Apps eine direkte, verschlüsselte App-zu-App-Verbindung. Ist das Gegenüber offline oder technisch nicht direkt erreichbar, wird nicht über einen Server ausgewichen. PEERfect zeigt den Status verständlich an und kann die Verbindung später erneut versuchen, sobald die Geräte wieder erreichbar sind.
- QR-Code und lokale Erkennung sind besonders für Begegnungen vor Ort gedacht. Der Einladungslink ist besonders für räumlich getrennte Personen gedacht. Keine Methode garantiert eine erfolgreiche Internetverbindung: NAT, Carrier-Grade-NAT, Firewalls, VPNs, wechselnde Netzwerkadressen und Android-Hintergrundbeschränkungen können direkte Verbindungen verhindern.
- Die lokale Geräteerkennung ist vor Implementierung auf Android hinsichtlich WLAN-/Bluetooth-Berechtigungen, Betriebssystemversionen, Energieverbrauch und tatsächlicher Gerätekompatibilität zu prüfen.
- Der persönliche Einladungslink/QR darf die Einstellung „Für niemanden sichtbar“ nicht stillschweigend umgehen. Die gesonderte Frage, ob und wie ein Nutzer trotz dieser Einstellung einen einzelnen Einladungstoken bewusst aktiv freigeben kann, bleibt weiterhin offen und muss separat entschieden werden.

**UI-Vorschlag:** Auf der Kontaktseite werden drei verständlich beschriftete Aktionen angeboten: „Per QR-Code verbinden“, „Einladungslink teilen“ und „Geräte in der Nähe finden“. Jede Aktion erhält eine kurze Erklärung, wann sie sinnvoll ist. Keine der drei Optionen wird als technisch zuverlässiger oder garantiert erfolgreich dargestellt, bevor sie praktisch getestet wurde.

**Status:** Produktentscheidung für alle drei gleichberechtigten Kontaktwege samt Grundverhalten bestätigt. Konkrete Android-Verfahren, Handshake-/Verbindungsprotokoll, Offline-Verhalten und Sicherheitsprüfung bleiben technische Prüfaufgaben. Keine App-Implementierung, Builds oder GitHub Actions gestartet.
