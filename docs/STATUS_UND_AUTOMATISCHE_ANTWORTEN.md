# PEERfect – Status und automatische Antworten

**Stand:** 14.12.2026  
**Status:** Produktkonzept; technische Umsetzung offen

## 1. Grundprinzip

Kontaktliste, Verbindungsstatus und persönliche Statusnachricht sind getrennte Funktionen. Es gibt keine öffentliche Nutzersuche und kein globales PEERfect-Nutzerverzeichnis. Statusinformationen werden ausschließlich im Kontext bereits bestätigter Kontakte behandelt.

## 2. Verbindungsstatus

Verbindliche Statusauswahl:

- **Online:** Nur bei frischer, authentisierter Ping-Antwort.
- **Beschäftigt:** Das Gerät antwortet ausdrücklich mit diesem Status. Beschäftigt verhindert die Ping-Antwort nicht.
- **Unbekannt:** Keine frische, verlässliche Antwort oder der Nutzer verbirgt seinen Präsenzstatus.

Einen Status **„Offline“ gibt es in PEERfect nicht**. Nichterreichbarkeit beweist keinen Offline-Zustand.

Die Privatsphäre-Einstellung **„Als Offline anzeigen“** zeigt Kontakten ausschließlich **„Unbekannt“**. Der tatsächliche Status, „Zuletzt online“ und indirekte Aktivitätshinweise bleiben verborgen. Auch eine Ping-Antwort darf den tatsächlichen Präsenzstatus nicht verraten.

Diese Anzeige ist eine Privatsphäre-Einstellung und löscht oder verändert keine bestehenden Kontakte. Nachrichten und Anrufe bleiben grundsätzlich möglich, soweit eine direkte Geräteverbindung zustande kommt. Eine ausbleibende Antwort wird niemals als Offline interpretiert.

## 3. Persönliche Statusnachricht

Zusätzlich zum Verbindungsstatus kann jeder Nutzer freiwillig einen eigenen kurzen Statustext setzen.

Beispiele:
- „Beschäftigt, bitte später schreiben.“
- „Bin gerade unterwegs.“
- „Zeit mit der Familie ❤️“
- „Bin im Urlaub.“
- „Melde mich später.“

Regeln:
- Keine Pflicht zur Eingabe.
- Freier, selbst formulierter Text.
- Jederzeit änderbar oder löschbar.
- Die konkrete Anzeige-/Ablaufdauer kann später als einfache Option ergänzt werden.
- Statusnachrichten sind kein Ersatz für den Verbindungsstatus.

**Noch zu präzisieren:** Ob eine persönliche Statusnachricht bei „Als Offline anzeigen“ ebenfalls verborgen wird und welche Sichtbarkeits-/Ablaufoptionen angeboten werden. Sie darf den verborgenen Präsenzstatus nicht indirekt verraten.

## 4. Automatische Antworten mit Ivy

PEERfect erhält eine optionale Funktion **„Automatische Antworten mit Ivy“**. Nutzer können eigene Antworten verfassen und verwalten. Ivy ist die freundliche Absenderin der automatischen Antwort; der Text stammt vom Nutzer.

Beispiel:
> „Andre schläft gerade. Er meldet sich, sobald er wach ist. ☺️“

Mögliche persönliche Vorlagen:
- Schlafenszeit
- Arbeit
- Beschäftigt
- Urlaub
- Unterwegs
- Freier eigener Text

Regeln und gewünschtes Bedienmodell:
- Nutzer können beliebig viele eigene Antworten anlegen, bearbeiten und löschen.
- Jede Antwort kann einen eigenen Namen und einen frei formulierten Nachrichtentext haben.
- Antworten lassen sich manuell aktivieren und deaktivieren.
- Optionale Zeitpläne und Ablaufzeiten sind vorgesehen.
- Der Nutzer entscheidet, welche Antwort gerade aktiv ist; eine automatische Auswahl nach Zeitplan kann optional hinzukommen.
- Die Antwort soll nicht bei jeder einzelnen Nachricht erneut gesendet werden. Eine Begrenzung pro Kontakt bzw. Zeitraum ist als Schutz vor Antwortschleifen vorgesehen; konkrete Intervalle sind noch festzulegen.
- Gruppenverhalten wird getrennt geregelt, damit Ivy nicht ungefragt auf jede Gruppennachricht antwortet.
- Keine automatische Antwort darf private Informationen offenlegen, die der Nutzer nicht selbst in den Antworttext aufgenommen hat.

## 5. Datenschutz und technische Grenzen

- Keine zentrale PEERfect-Infrastruktur und kein Server-Fallback. Die Funktion muss mit der direkten App-zu-App-Architektur vereinbar sein.
- Automatische Antworten werden auf dem Gerät vorbereitet und nur über eine bestehende direkte, verschlüsselte Verbindung versendet.
- Ist das Gerät ausgeschaltet, die App beendet oder keine direkte Verbindung möglich, kann keine sofortige automatische Antwort garantiert werden. Es darf keine serverseitige Speicherung oder Antwortsimulation geben.
- Android-Hintergrundbeschränkungen und die tatsächliche Erreichbarkeit müssen bei der technischen Planung berücksichtigt und verständlich erklärt werden.
- Die Wechselwirkung zwischen „Als Offline anzeigen“ (Anzeige nach außen: „Unbekannt“), persönlicher Statusnachricht und automatischen Antworten muss vor der Implementierung eindeutig festgelegt werden. Insbesondere darf eine automatische Antwort nicht unbeabsichtigt einen verborgenen Online- oder Aktivitätsstatus verraten.

## 6. Offene Punkte vor der Implementierung

1. Soll „Als Offline anzeigen“ persönliche Statusnachrichten ebenfalls verbergen?
2. Soll „Als Offline anzeigen“ automatische Antworten standardmäßig deaktivieren, oder darf eine ausdrücklich freigegebene Autoantwort weiterhin versendet werden?
3. Welche Zeitplan- und Ablaufoptionen sind sinnvoll und einfach bedienbar?
4. Welcher Zeitraum verhindert wiederholte Antworten pro Kontakt, ohne wichtige Nachrichten zu unterdrücken?
5. Wie werden automatische Antworten in Einzelchats und Gruppen getrennt behandelt?
6. Welche Android-Hintergrundzustände erlauben eine zuverlässige direkte Antwort, ohne Server oder Relay?

**Status:** Grundidee und persönliche Textgestaltung bestätigt; Detailregeln, Android-Verhalten und technische Umsetzung offen. Keine App-Implementierung, Builds oder GitHub Actions gestartet.
