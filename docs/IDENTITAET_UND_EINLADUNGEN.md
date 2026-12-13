# PEERfect – Einfaches Profil, Einladungen und technisches Gerätevertrauen

**Stand:** 13.12.2026  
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
4. Das einfache Gruppenrechte-UI und die Inhaberübergabe bei Austritt konzeptionell abschließen und mit dem Chat- und Dateifreigabemodell abgleichen.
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


## Ergänzung vom 14.12.2026 – Verbindlicher Ablauf bei Inhaberwechsel und Austritt

Die Inhaberübergabe ist nun konzeptionell festgelegt:

- Der Inhaber kann die Verantwortung jederzeit an ein bestehendes Gruppenmitglied übertragen – auch an ein Mitglied, das bisher kein Administrator ist.
- Die ausgewählte Person muss die Übernahme ausdrücklich annehmen. Erst danach wechselt die Inhaberschaft. Bis dahin bleibt der bisherige Inhaber verantwortlich.
- Bei Ablehnung oder ausbleibender Bestätigung bleibt alles unverändert. Der Inhaber kann eine andere Person auswählen oder den Vorgang abbrechen.
- Verlässt der Inhaber die Gruppe, wird die Übergabe zuerst abgeschlossen. Danach tritt er aus; die Gruppe und ihr Verlauf bleiben bestehen.
- Bei einer Übertragung ohne Austritt wird der bisherige Inhaber zum normalen Mitglied. Der neue Inhaber kann ihm bei Bedarf erneut Administratorrechte geben.
- Nimmt niemand die Verantwortung an, kann der Inhaber den Austritt abbrechen oder die Gruppe nach deutlicher Warnung und zusätzlicher Bestätigung endgültig löschen.
- Ist der Inhaber das letzte Mitglied, kann er die Gruppe endgültig löschen.
- Es gibt keine automatische oder zufällige Zuweisung der Inhaberschaft. Eine erfolgreiche Übergabe wird allen Gruppenmitgliedern angezeigt.

Die Gruppe darf nicht ohne Inhaber zurückbleiben. Die Möglichkeit zum Austritt bleibt bestehen; beim Inhaber ist dafür eine bestätigte Übergabe oder die bewusste Löschung der Gruppe erforderlich.

**Abgrenzung:** Diese Regel betrifft ausschließlich die Gruppeninhaberschaft. Sie gibt Gruppenmitgliedern keinerlei zusätzliche Rechte auf private Dateien oder persönliche Freigaben anderer Nutzer.
