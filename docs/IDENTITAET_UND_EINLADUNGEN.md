# PEERfect – Einfaches Profil, Einladungen und technisches Gerätevertrauen

**Stand:** 14.12.2026  
**Status:** Produktvorgaben teilweise bestätigt; technische Umsetzung noch offen  
**Arbeitsbranch:** `development`  
**Android Application ID:** `de.vold3mort.peerfect`

## 1. Leitgedanke

PEERfect soll ein unkomplizierter Messenger für Familie und Freunde sein. Die Nutzung darf nicht durch eine aufwendige Identitätsprüfung oder die Eingabe persönlicher Daten erschwert werden.

**Für den sichtbaren Einstieg gilt:**
- Nach der Installation muss der Nutzer genau einen Namen eingeben.
- Der Name darf Klarname oder frei gewählter Nickname sein.
- Profilfoto ist freiwillig.
- Weitere Profilangaben sind freiwillig.
- Keine Pflichtangabe von Telefonnummer, E-Mail-Adresse, Geburtsdatum, Anschrift oder Klarnamen.
- Gezielte Suche nach Nutzern anhand ihres eindeutigen Namens ist möglich; es gibt aber kein frei browsbares Gesamtverzeichnis aller Nutzer.
- Nutzer können Freundschaftsanfragen senden; der Empfänger nimmt an oder lehnt ab.
- Bei Annahme ordnet der Empfänger den Kontakt in seiner eigenen Kontaktliste als „Freund“ oder „Familie“ ein.
- Gruppen können über die Suche gefunden werden, sofern sie öffentlich sind. Private Gruppen erscheinen nicht in Suchergebnissen.

Die Anmeldung soll anonym bzw. pseudonym möglich sein. Andere Nutzer müssen keine privaten Kontaktdaten erfahren. Ein Anzeigename ist keine verifizierte bürgerliche Identität.

## 2. Namenssuche, Freundschaften und Kontaktkategorien

- Jeder Anzeigename muss innerhalb von PEERfect eindeutig sein.
- Ist ein Name bereits vergeben, muss bei der Registrierung ein anderer Name gewählt werden.
- Nutzer können gezielt nach Namen suchen. Es gibt keine allgemeine Mitgliederliste zum Durchstöbern.
- Aus einem Suchtreffer kann eine Freundschaftsanfrage gesendet werden.
- Der Empfänger kann die Anfrage annehmen oder ablehnen.
- Bei Annahme wird der Kontakt aufgenommen; der Empfänger ordnet ihn in seiner eigenen Kontaktliste als „Freund“ oder „Familie“ ein.
- Diese Kategorie ist privat und individuell pro Nutzer. Dieselbe Person kann bei verschiedenen Nutzern unterschiedlich kategorisiert sein.
- Suchergebnisse sollen nur die für das Finden und Zuordnen notwendigen Profilinformationen zeigen. Profilfoto bleibt optional.

## 3. Familie und Freunde – kein starrer Familienkreis

PEERfect ist nicht auf einen geschlossenen Familienverbund beschränkt. Einladungen dürfen auch über den engeren Familienkreis hinausgehen.

**Beispiel:** Die Ehefrau eines Nutzers kann selbst eine Freundin zu PEERfect einladen. Diese Freundin kann anschließend – entsprechend den Freigabe- und Gruppenregeln – mit den eingeladenen Personen kommunizieren.

Produktvorgabe:
- Einladungen sollen nicht ausschließlich einem zentralen Familienverwalter vorbehalten sein.
- Ein normales Mitglied soll andere Personen einladen können.
- Eingeladene Personen entscheiden selbst, welchen Namen sie verwenden und ob sie ein Profilfoto hinzufügen.
- Die konkrete Einladung bestimmt, in welchen Chat, Kontaktkreis oder welche Gruppe die eingeladene Person aufgenommen wird. Eine Einladung darf nicht automatisch Zugriff auf sämtliche privaten Chats oder Dateien des Einladenden bzw. anderer Mitglieder gewähren.
- Es gibt keine automatische globale Sichtbarkeit aller PEERfect-Nutzer.

Die genaue UX – persönlicher Kontakt, Gruppenbeitritt oder beides – wird in der Chat- und Gruppenplanung konkretisiert.

## 4. Unsichtbare technische Identität – keine Hürde für Nutzer

Auch wenn Nutzer keine persönlichen Daten angeben müssen, benötigt die App intern technische Kennungen und kryptografische Schlüssel, um Geräte sicher zuzuordnen und unberechtigte Verbindungen abzuwehren.

Diese Technik soll im Hintergrund bleiben:
- Zufällige interne Nutzer-ID, nicht aus Name oder Kontaktdaten abgeleitet.
- Eigene Geräte-ID pro Installation/Gerät.
- Kryptografische Schlüssel für sichere Verbindungen und Ende-zu-Ende-Schutz.
- Private Schlüssel bleiben auf dem Gerät und werden über geeignete Android-Sicherheitsfunktionen geschützt.
- Keine Eingabe oder Anzeige von Schlüsselmaterial im normalen Anmeldeablauf.
- Keine Telefonnummer oder E-Mail-Adresse als Voraussetzung für die Identität.
- Einladungen und Beitritte müssen kryptografisch gegen Manipulation und unberechtigte Nutzung abgesichert sein.

Diese internen Kennungen sind keine Pflicht-Profilfelder und machen aus dem Nutzer keine öffentlich identifizierbare Person.

## 5. Einfacher Erststart – bestätigter Produktwunsch

1. PEERfect installieren und öffnen.
2. Einen Anzeigenamen eingeben (Pflicht).
3. Optional Profilfoto hinzufügen.
4. Messenger öffnen und Kontakte per Einladung hinzufügen bzw. einer Einladung folgen.

Keine Pflicht-Familiengründung, kein Ausfüllen eines persönlichen Profils und keine Verifikation über Telefonnummer oder E-Mail-Adresse.

## 6. Gruppen und Einladungen – Zielbild

Einladungen sollen leicht teilbar sein, zum Beispiel über QR-Code oder einen sicheren Einladungslink. Sie bleiben zusätzlich zum neuen Such-/Freundschaftsmodell als einfacher Weg für direkte Kontakte oder Gruppeneinladungen möglich.

**Gruppensichtbarkeit und Rechte – einfaches Bedienkonzept:**
- Jeder PEERfect-Nutzer darf eine Gruppe erstellen; es gibt keine Beschränkung auf zentrale oder Familienadministratoren.
- Der Ersteller ist zunächst Gruppeninhaber und kann bei Bedarf weitere Administratoren bestimmen.
- Gruppen haben die Sichtbarkeit „Öffentlich“ oder „Privat“. Öffentliche Gruppen sind über die Suche auffindbar; private Gruppen nicht.
- Wird ein Nutzer zu einer Gruppe hinzugefügt/eingeladen oder tritt er einer öffentlichen Gruppe bei, wird er direkt Mitglied. Es gibt keine zusätzliche Anfrage- oder Bestätigungsrunde. Jedes Mitglied kann die Gruppe jederzeit selbstständig verlassen.
- Der Ersteller entscheidet über Gruppenrechte. Die Bedienung soll mit verständlichen Bezeichnungen und einfachen Schaltern statt technischen Berechtigungsbegriffen erfolgen.
- **Vorgeschlagenes Standardmodell:** Mitglieder können Gruppeninhalte ansehen und Nachrichten senden. Gruppeninhaber und ausdrücklich ernannte Administratoren dürfen Gruppeninformationen bearbeiten und Mitglieder entfernen.
- Das Recht, weitere Mitglieder einzuladen, kann der Ersteller zusätzlich für alle Mitglieder freischalten oder auf Administratoren begrenzen.
- Der Ersteller kann weitere Administratoren ernennen. Die Rechte sollen sich auf wenige leicht verständliche Optionen beschränken, statt eine komplizierte Einzelberechtigungsmatrix zu verlangen.
- Nur der Gruppeninhaber darf die Gruppe endgültig löschen oder die Inhaberschaft übertragen. Verlässt der Inhaber die Gruppe, muss die Inhaberschaft vorher übertragen oder ein klarer Übergabeablauf angeboten werden.
- Jedes Mitglied darf unabhängig von Gruppenregeln jederzeit selbst austreten. Diese Möglichkeit kann nicht durch den Ersteller deaktiviert werden.
- Die konkrete Vorschau öffentlicher Gruppen (z. B. Name, Bild, Beschreibung) wird noch festgelegt.
- Die Auffindbarkeit einer Gruppe darf keine Einsicht in private Chats, Dateien oder nicht freigegebene Mitgliederinformationen ermöglichen.
- Rechte für Datei- und Ordnerfreigaben bleiben zusätzlich durch die jeweiligen Dateieigentümer kontrolliert; Gruppenmitgliedschaft allein öffnet keine persönlichen Dateibereiche.

Sicherheitsanforderungen:
- Einladung enthält einen kryptografisch zufälligen, ausreichend starken Token.
- Token ist zeitlich begrenzt und widerrufbar.
- Einmalige oder ausdrücklich begrenzte Verwendung; die genaue Regel wird je Einladungsart festgelegt.
- Serverseitig möglichst nur ein sicherer Token-Hash.
- Einladung darf keine dauerhafte universelle Zugangsberechtigung sein.
- Beitritt ordnet die eingeladene Person nur dem vorgesehenen Kontakt-/Gruppenkontext zu.
- Einladungen dürfen keine bestehenden privaten Chats, Dateien oder Freigaben offenlegen.
- Keine öffentliche Suche nach Nutzern anhand von Namen.

## 7. Geräte und Verlust

- Jedes Gerät erhält eine eigene interne Geräte-ID und eigene Geräteschlüssel.
- Ein Gerätewechsel darf nicht dazu führen, dass ein privater Schlüssel ungeschützt kopiert wird.
- Verlorene Geräte müssen sperrbar sein.
- Ein gesperrtes Gerät darf keine neuen Sitzungen oder Zugriffe erhalten.
- Wiederherstellung und Hinzufügen eines weiteren Geräts müssen möglichst einfach sein, dürfen aber keine kryptografische Hintertür schaffen.
- Bereits heruntergeladene oder gespeicherte Inhalte können nicht zuverlässig fern gelöscht werden.

## 8. Privatsphäre und Grenzen der Anonymität

PEERfect soll gegenüber anderen Nutzern pseudonyme Nutzung ermöglichen: Nickname statt Klarname, keine Pflicht-Kontaktdaten und kein öffentliches Verzeichnis.

Technisch notwendige Verbindungs- und Sicherheitsmetadaten können je nach späterem Serverdesign dennoch anfallen. Vor der Implementierung muss transparent festgelegt werden, welche minimalen Daten ein Signalisierungsdienst verarbeitet und wie lange sie gespeichert werden. Daher keine pauschale Behauptung vollständiger Anonymität gegenüber dem Betreiber oder der Netzwerkinfrastruktur.

## 9. Noch offene technische Entscheidungen

1. Wie können Nutzer neue Geräte hinzufügen oder nach Verlust wieder Zugang erhalten, ohne persönliche Pflichtdaten zu verlangen?
2. Welche Regeln gelten für Namenssuche (Teilstrings, exakte Treffer, Missbrauchsschutz und Namenswechsel)?
3. Welche Informationen zeigt ein Nutzer-Suchergebnis vor Annahme einer Freundschaftsanfrage?
4. Gruppenrechte-UI konkretisieren und den festgelegten Inhaberübergabeablauf mit dem Chat- und Dateifreigabemodell abgleichen.
5. Welche Informationen zeigt die Suche zu öffentlichen Gruppen?
6. Wie sehen Einladungslink, QR-Code, Ablaufzeit und Widerruf konkret aus?
7. Welche minimalen Metadaten benötigt der Signalisierungsdienst?

## 10. Nicht-Ziele

- Keine Pflicht-Klarnamen.
- Keine Pflicht-Telefonnummer oder E-Mail-Adresse.
- Kein Pflicht-Profilfoto.
- Kein frei browsbares Gesamtverzeichnis aller Nutzer (gezielte Namenssuche ist ausdrücklich vorgesehen).
- Private Gruppen dürfen nicht über die Suche auffindbar sein.
- Mitglieder müssen eine Gruppe jederzeit selbstständig verlassen können.
- Kein zentraler Familienverwalter als zwingende Hürde für jede Einladung.
- Keine Offenlegung privater Chats oder Dateien allein durch Annahme einer Einladung.
- Keine Behauptung vollständiger Anonymität gegenüber technischer Infrastruktur.

## 11. Nächste Umsetzungsschritte nach Architekturfreigabe

1. Kontakt- und Gruppenmodell einschließlich Einladungen ausarbeiten.
2. Minimal erforderliche interne Nutzer-/Gerätekennungen definieren.
3. Sichere Einladungslinks und Beitrittsablauf spezifizieren.
4. Gerätesicherung, Gerätewechsel und Wiederherstellung planen.
5. Signalisierungsdienst auf minimale Metadaten begrenzen.
6. Erst danach Datenmodelle und Android-Implementierung anlegen.



## Ergänzung vom 14.12.2026 – Automatische Nachfolge bei Austritt des Gruppeninhabers

Beim Austritt des Gruppeninhabers gilt folgende vereinfachte Nachfolgeregel:

- Automatisch neuer Gruppeninhaber wird der dienstälteste noch aktive Administrator, also der verbleibende Administrator, der am längsten ununterbrochen Administrator dieser Gruppe ist.
- Die automatische Übergabe wird allen Gruppenmitgliedern transparent angezeigt. Gruppe, Mitglieder, Nachrichten und Einstellungen bleiben erhalten.
- Möchte der ausgewählte Administrator die Verantwortung nicht übernehmen, kann er die Inhaberschaft an einen anderen bestehenden Administrator übertragen.
- Gibt es keinen weiteren Administrator, wird ein verbleibendes Gruppenmitglied gefragt, ob es die Inhaberschaft übernehmen möchte. Die Nachfolge muss geklärt sein, bevor der bisherige Inhaber seine Mitgliedschaft beendet.
- Der bisherige Inhaber verlässt die Gruppe erst mit erfolgreicher Nachfolge. Seine Inhaberrechte enden mit dem Austritt.
- Die Gruppe wird nicht automatisch aufgelöst, nur weil der bisherige Inhaber geht. Erst wenn das letzte Mitglied die Gruppe verlässt, wird sie aufgelöst.
- Die Nachfolgeregel betrifft ausschließlich die Gruppeninhaberschaft. Persönliche Datei- und Ordnerfreigaben bleiben davon unberührt.

Jedes Mitglied behält das Recht, die Gruppe selbstständig zu verlassen. Die automatische Nachfolge stellt sicher, dass eine Gruppe nicht versehentlich ohne verantwortlichen Inhaber zurückbleibt.

**Status:** Produktentscheidung abgeschlossen; technische Umsetzung und UI bleiben offen.


## Ergänzung vom 14.12.2026 – Standardrollen, Gruppenrechte und Security Bot Ivy

Die Gruppenrechte werden zunächst mit drei verständlichen Rollen umgesetzt: Gruppeninhaber, Administrator und Mitglied. Der Nutzer hat die konkrete Ausgestaltung an die Konzeption delegiert; einfache Bedienung hat Vorrang vor einer komplexen Rechte-Matrix.

### Standardrechte

- Mitglieder dürfen Gruppeninhalte lesen, Nachrichten schreiben, auf Nachrichten reagieren, Bilder/Dateien im Gruppenchat teilen und eigene Nachrichten löschen.
- Administratoren dürfen zusätzlich Gruppenname/Bild/Beschreibung ändern, Mitglieder verwalten, andere Nachrichten moderieren/löschen, Mitglieder zeitweise stummschalten und Ivy konfigurieren.
- Nur der Gruppeninhaber darf Administratoren ernennen/entfernen, die Inhaberschaft übertragen oder die Gruppe endgültig löschen.
- Der Inhaber kann bestimmen, ob alle Mitglieder oder nur Administratoren neue Mitglieder einladen dürfen.
- Jedes Mitglied darf die Gruppe jederzeit verlassen. Beim Austritt des Inhabers gilt die bereits dokumentierte automatische Nachfolgeregel.
- Gruppenmitgliedschaft allein gewährt keinerlei Zugriff auf persönliche Datei- und Ordnerfreigaben.

### PEERfect Security Bot „Ivy“

- Ivy ist ein optionales virtuelles Gruppenmitglied und kann bei der Gruppenerstellung hinzugefügt oder später aktiviert werden.
- Vorgesehener Avatar: eigenständiger freundlicher weißer Roboter mit blau leuchtenden Augen und Schutzschild; der Nutzer hat das generierte Motiv als Ivy-Avatar ausgewählt.
- „Ivy“ bleibt bis zur Markenprüfung vor öffentlicher Veröffentlichung ein vorläufiger Name.
- Standard: erster Verstoß = freundlicher Hinweis; zweiter = Verwarnung; dritter = 60 Minuten Stummschaltung; weitere Verstöße = Administratorbenachrichtigung und menschliche Entscheidung.
- Verstöße werden je Mitglied in einem rollierenden 24-Stunden-Fenster gezählt; nach 24 Stunden ohne weiteren Verstoß verfällt die Verwarnungsserie.
- Ivy darf keine Mitglieder entfernen, keine dauerhaften Strafen verhängen und keine Gruppeninhaber-/Administratorrechte ändern. Administratoren können Stummschaltungen aufheben oder verlängern.
- Erkennung muss Kontext beachten und darf nicht allein aufgrund eines einzelnen mehrdeutigen Wortes bestrafen.
- Alle Gruppenmitglieder müssen sehen können, dass Ivy aktiv ist und Gruppeninhalte zur Moderation ausgewertet werden.
- Ivy darf nur den Gruppenraum auswerten, in dem sie aktiviert ist. Kein Zugriff auf private Einzelchats oder persönliche, nicht freigegebene Dateien.
- E2EE bleibt verbindlich: keine heimliche Entschlüsselung auf einem zentralen Server. Die technische Umsetzung muss Bot-Teilnahme bzw. lokale/on-device Analyse mit transparenter Vertrauensentscheidung und ohne Klartextweitergabe an den Signalisierungsdienst ermöglichen.
- Moderationsereignisse müssen nachvollziehbar, gruppenbezogen und datensparsam protokolliert werden. Endgültige Ausschlüsse bleiben menschliche Entscheidungen.

**Status:** Produktgrundmodell festgelegt; konkrete UI und technische Architektur offen.


## Ergänzung vom 14.12.2026 – Dateifreigaben

Das verbindliche Dateifreigabe-Grundmodell ist in [docs/FREIGABEN_UND_DATEIRECHTE.md](FREIGABEN_UND_DATEIRECHTE.md) vollständig beschrieben.

Kurzregeln:
- Jeder Nutzer besitzt einen persönlichen lokalen Dateibereich. Standardmäßig bleibt alles privat.
- Zugriff entsteht nur durch eine konkrete Personen- oder Gruppenfreigabe. Gruppenmitgliedschaft allein berechtigt nicht zum Zugriff auf persönliche Dateien.
- Gruppenfreigaben gelten standardmäßig nur für Mitglieder, die zum Freigabezeitpunkt bereits in der Gruppe sind. Künftige Mitglieder können nur durch eine ausdrückliche Option eingeschlossen werden.
- Ansehen und Herunterladen sind Standard; Hochladen ist standardmäßig aus. Empfänger erhalten niemals ein Löschrecht.
- Ordnerrechte werden vererbt; individuelle Datei-/Unterordner-Ausnahmen dürfen keine übergeordneten Freigabegrenzen umgehen.
- Fremde Freigaben können nicht weitergeteilt werden.
- Uploads werden als neue Dateien direkt auf dem Gerät des Zielordner-Eigentümers gespeichert und überschreiben nichts automatisch.
- Widerruf verhindert zukünftige Zugriffe, nicht den Zugriff auf bereits heruntergeladene Kopien.
- Ausschließlich direkte verschlüsselte P2P-Dateiübertragung ohne Cloudspeicher, TURN oder Relay. Offline-Geräte führen zu pausierten Transfers.
- Der Eigentümer autorisiert Dateioperationen; Gruppenadministratoren erhalten keine zusätzlichen persönlichen Dateirechte.
- Empfänger dürfen niemals Originaldateien oder Ordner des Eigentümers löschen. Es existiert keine Löschberechtigung für Empfänger; nur der Eigentümer kann eigene Originale löschen. Upload-Recht bedeutet ausschließlich neue Dateien in einen freigegebenen Upload-Ordner senden, ohne vorhandene Inhalte zu verändern oder zu entfernen.

**Status:** Produktgrundmodell festgelegt; technische Umsetzung und UI bleiben offen.


## Ergänzung vom 14.12.2026 – Ausschließlich der Eigentümer darf löschen

Verbindliche Nutzerentscheidung: In PEERfect darf ein Empfänger unter keinen Umständen Dateien oder Ordner des Eigentümers löschen. Eine Löschfunktion oder Löschberechtigung wird Empfängern in der Freigabeoberfläche nicht angeboten und technisch nicht vorgesehen. Dies gilt ebenso für Gruppenmitglieder und Gruppenadministratoren. Nur der Eigentümer kann eigene Originaldateien und Ordner löschen oder in den Papierkorb verschieben. Ein ausdrücklich erlaubter Upload bedeutet ausschließlich das Hinzufügen neuer Dateien in den freigegebenen Upload-Ordner; vorhandene Dateien dürfen dadurch weder überschrieben noch verändert oder gelöscht werden.


## Verbindliche Ergänzung vom 14.12.2026 – Profil unsichtbar bedeutet vollständig nicht auffindbar

Der Nutzer hat die Sicherheitsregel eindeutig bestätigt: **Wenn jemand „Für niemanden sichtbar“ wählt, darf er von anderen PEERfect-Nutzern überhaupt nicht gefunden werden – auch nicht durch die exakte Eingabe seines eindeutigen Namens.** Unsichtbarkeit ist nicht nur das Verbergen von Profilfeldern, sondern eine vollständige Sperre der Auffindbarkeit.

- Keine Treffer in Namenssuche, auch nicht bei exaktem Namen.
- Keine alternative Suche oder direkte Profilauflösung, die die Unsichtbarkeit umgeht.
- Bereits bestätigte Freunde und Familienkontakte bleiben in den privaten Kontaktlisten erhalten; bestehende Kontakte werden nicht automatisch gelöscht.
- Neue Kontaktanfragen über Such- oder Umgehungswege sind nicht möglich.
- Die Sperre muss technisch/serverseitig für alle Auffindbarkeits-Endpunkte gelten und darf nicht nur optisch in der App umgesetzt werden.
- Tests müssen sicherstellen, dass auch exakte Namenssuche und alternative Endpunkte weder Profil noch Existenz des unsichtbaren Kontos offenlegen.

Diese Vorgabe ist eine verbindliche Datenschutz- und Sicherheitsanforderung und hat Vorrang vor der allgemeinen Namenssuche.


## Verbindliche Architekturergänzung vom 14.12.2026 – keine zentrale Auffindbarkeit

Das bisherige Konzept der gezielten Namenssuche und eines zentralen Signalisierungsdienstes wird durch eine vollständig dezentrale App-zu-App-Kommunikation ersetzt.

- Keine globale Namenssuche und kein zentrales PEERfect-Nutzerverzeichnis.
- Kontaktaufnahme über einen persönlich erzeugten, teilbaren Sichtbarkeits-/Kontakteinladungslink oder alternativ über den dazugehörigen QR-Code.
- Link und QR-Code können über einen selbst gewählten Kanal weitergegeben werden, z. B. E-Mail oder Messenger.
- Der Besitz oder das Öffnen des Links/QR-Codes stellt keine Freundschaft her. Es wird nur eine Kontaktanfrage ermöglicht; der Empfänger muss ausdrücklich annehmen oder ablehnen.
- Ein weitergeleiteter Link kann von Dritten verwendet werden; die zwingende Bestätigung durch den Empfänger bleibt deshalb bestehen.
- Keine zentrale PEERfect-Signalisierung, Kontaktvermittlung, Kontodatenbank oder Relay-Infrastruktur. Nachrichten und Dateien sollen direkt zwischen den Apps übertragen werden.
- Wenn ein Gerät nicht direkt erreichbar ist, wird keine externe Vermittlung oder Zwischenspeicherung eingesetzt. Die App erklärt das Problem und unterstützt mit einer Verbindungsdiagnose.
- Die bisherige Idee einer öffentlichen Gruppensuche ist mit dem Wegfall eines zentralen Verzeichnisses nicht vereinbar und muss durch ein dezentrales Einladungs-/Teilungsmodell ersetzt werden.

**Offene Sicherheitsfrage:** Vollständige Unsichtbarkeit („Für niemanden sichtbar“) bleibt bestehen. Eine bewusst erstellte persönliche Einladung muss als explizite, vom Nutzer kontrollierte Freigabe behandelt werden und darf nicht zu allgemeiner Auffindbarkeit führen. Widerruf, Ablauf, Mehrfachverwendung, Replay-Schutz und sichere direkte Übermittlung sind noch auszuarbeiten.

**Status:** Produktprinzipien für Link/QR und Empfängerbestätigung bestätigt; technische Umsetzung und dezentrales Verbindungsprotokoll offen.
