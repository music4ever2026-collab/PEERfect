# PEERfect

**Direkte Kommunikation. Persönliches Vertrauen. Keine zentrale Vermittlungsinfrastruktur.**

PEERfect ist ein deutschsprachiger Android-Entwurf für Einzelchats, Gruppen, Datei- und Ordnerfreigaben, Anrufe, Status und Ivy-Antworten. Die Architektur sieht ausschließlich direkte App-to-App-Verbindungen vor. Ohne erreichbaren direkten Pfad wartet die App; keine Server-, STUN/TURN-, Relay- oder Cloud-Ausweichroute. Android 10 (API 29) und individuelles Gerätevertrauen sind die Grundlage.

**Stand 26.12.2026:** Architekturentwicklung auf `development`. Noch keine App/kein APK, keine Implementierungsfreigabe und keine nachgewiesenen Gerätetests.

## Dokumentation

- [Aktueller Arbeitsstand / Handoff](docs/HANDOFF.md)
- [SecureSession und Geräteidentität](docs/ARCHITEKTUR_SECURESESSION_UND_GERAETEIDENTITAET.md)
- [Recovery, Schlüsselrotation und Backup](docs/ARCHITEKTUR_RECOVERY_ROTATION_UND_BACKUP.md)
- [Pairing und Sicherheits-Prüfplan](docs/ARCHITEKTUR_PAIRING_UND_SICHERHEITSPRUEFPLAN.md)
- [Direkte Verbindungen und Grenzen](docs/TECHNISCHE_MACHBARKEIT_DIREKTVERBINDUNGEN.md)
- [Verbindungsmanager](docs/ARCHITEKTUR_ZENTRALER_VERBINDUNGSMANAGER.md)
- [Kontakte und Einladungen](docs/KONTAKTE_EINLADUNGEN_GERAETE.md)
- [Dateifreigaben](docs/FREIGABEN_UND_DATEIRECHTE.md)
- [Praxistestplan](docs/PRAXISTESTPLAN_DIREKTVERBINDUNGEN_UND_PING.md)

Package-ID: `de.vold3mort.peerfect`.
