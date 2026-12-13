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
- Keine öffentliche Benutzer- oder Familiensuche.
- Kontakte kommen über Einladungen in PEERfect.

Die Anmeldung soll anonym bzw. pseudonym möglich sein. Andere Nutzer müssen keine privaten Kontaktdaten erfahren. Ein Anzeigename ist keine verifizierte bürgerliche Identität.

## 2. Familie und Freunde – kein starrer Familienkreis

PEERfect ist nicht auf einen geschlossenen Familienverbund beschränkt. Einladungen dürfen auch über den engeren Familienkreis hinausgehen.

**Beispiel:** Die Ehefrau eines Nutzers kann selbst eine Freundin zu PEERfect einladen. Diese Freundin kann anschließend – entsprechend den Freigabe- und Gruppenregeln – mit den eingeladenen Personen kommunizieren.

Produktvorgabe:
- Einladungen sollen nicht ausschließlich einem zentralen Familienverwalter vorbehalten sein.
- Ein normales Mitglied soll andere Personen einladen können.
- Eingeladene Personen entscheiden selbst, welchen Namen sie verwenden und ob sie ein Profilfoto hinzufügen.
- Die konkrete Einladung bestimmt, in welchen Chat, Kontaktkreis oder welche Gruppe die eingeladene Person aufgenommen wird. Eine Einladung darf nicht automatisch Zugriff auf sämtliche privaten Chats oder Dateien des Einladenden bzw. anderer Mitglieder gewähren.
- Es gibt keine automatische globale Sichtbarkeit aller PEERfect-Nutzer.

Die genaue UX – persönlicher Kontakt, Gruppenbeitritt oder beides – wird in der Chat- und Gruppenplanung konkretisiert.

## 3. Unsichtbare technische Identität – keine Hürde für Nutzer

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

## 4. Einfacher Erststart – bestätigter Produktwunsch

1. PEERfect installieren und öffnen.
2. Einen Anzeigenamen eingeben (Pflicht).
3. Optional Profilfoto hinzufügen.
4. Messenger öffnen und Kontakte per Einladung hinzufügen bzw. einer Einladung folgen.

Keine Pflicht-Familiengründung, kein Ausfüllen eines persönlichen Profils und keine Verifikation über Telefonnummer oder E-Mail-Adresse.

## 5. Einladungen – Zielbild

Einladungen sollen leicht teilbar sein, zum Beispiel über QR-Code oder einen sicheren Einladungslink.

Sicherheitsanforderungen:
- Einladung enthält einen kryptografisch zufälligen, ausreichend starken Token.
- Token ist zeitlich begrenzt und widerrufbar.
- Einmalige oder ausdrücklich begrenzte Verwendung; die genaue Regel wird je Einladungsart festgelegt.
- Serverseitig möglichst nur ein sicherer Token-Hash.
- Einladung darf keine dauerhafte universelle Zugangsberechtigung sein.
- Beitritt ordnet die eingeladene Person nur dem vorgesehenen Kontakt-/Gruppenkontext zu.
- Einladungen dürfen keine bestehenden privaten Chats, Dateien oder Freigaben offenlegen.
- Keine öffentliche Suche nach Nutzern anhand von Namen.

## 6. Geräte und Verlust

- Jedes Gerät erhält eine eigene interne Geräte-ID und eigene Geräteschlüssel.
- Ein Gerätewechsel darf nicht dazu führen, dass ein privater Schlüssel ungeschützt kopiert wird.
- Verlorene Geräte müssen sperrbar sein.
- Ein gesperrtes Gerät darf keine neuen Sitzungen oder Zugriffe erhalten.
- Wiederherstellung und Hinzufügen eines weiteren Geräts müssen möglichst einfach sein, dürfen aber keine kryptografische Hintertür schaffen.
- Bereits heruntergeladene oder gespeicherte Inhalte können nicht zuverlässig fern gelöscht werden.

## 7. Privatsphäre und Grenzen der Anonymität

PEERfect soll gegenüber anderen Nutzern pseudonyme Nutzung ermöglichen: Nickname statt Klarname, keine Pflicht-Kontaktdaten und kein öffentliches Verzeichnis.

Technisch notwendige Verbindungs- und Sicherheitsmetadaten können je nach späterem Serverdesign dennoch anfallen. Vor der Implementierung muss transparent festgelegt werden, welche minimalen Daten ein Signalisierungsdienst verarbeitet und wie lange sie gespeichert werden. Daher keine pauschale Behauptung vollständiger Anonymität gegenüber dem Betreiber oder der Netzwerkinfrastruktur.

## 8. Noch offene technische Entscheidungen

1. Wie können Nutzer neue Geräte hinzufügen oder nach Verlust wieder Zugang erhalten, ohne persönliche Pflichtdaten zu verlangen?
2. Wie sehen Einladungslink, QR-Code, Ablaufzeit und Widerruf konkret aus?
3. Wird ein Kontakt nach Einladung zunächst als Einzelkontakt angelegt, oder kann die Einladung direkt in eine Gruppe führen?
4. Welche Informationen sieht der Einladende vor und nach Annahme der Einladung?
5. Welche minimalen Metadaten benötigt der Signalisierungsdienst?

## 9. Nicht-Ziele

- Keine Pflicht-Klarnamen.
- Keine Pflicht-Telefonnummer oder E-Mail-Adresse.
- Kein Pflicht-Profilfoto.
- Keine öffentliche Benutzer- oder Familiensuche.
- Kein zentraler Familienverwalter als zwingende Hürde für jede Einladung.
- Keine Offenlegung privater Chats oder Dateien allein durch Annahme einer Einladung.
- Keine Behauptung vollständiger Anonymität gegenüber technischer Infrastruktur.

## 10. Nächste Umsetzungsschritte nach Architekturfreigabe

1. Kontakt- und Gruppenmodell einschließlich Einladungen ausarbeiten.
2. Minimal erforderliche interne Nutzer-/Gerätekennungen definieren.
3. Sichere Einladungslinks und Beitrittsablauf spezifizieren.
4. Gerätesicherung, Gerätewechsel und Wiederherstellung planen.
5. Signalisierungsdienst auf minimale Metadaten begrenzen.
6. Erst danach Datenmodelle und Android-Implementierung anlegen.
