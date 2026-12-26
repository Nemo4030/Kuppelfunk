<p align="center"><img src="bilder/kopf.png" alt="Kuppelfunk: Setup und Hauptfenster" width="860"></p>

# Kuppelfunk

**Steuere einen Windows-PC drahtlos von einem zweiten PC aus. Auch dort, wo es weder Router noch Internet gibt.**

Der PC am Teleskop, in der Werkstatt oder auf dem Feld sendet sein eigenes WLAN. Du verbindest dich mit dem Laptop, siehst seinen Bildschirm und bedienst ihn, als säßest du davor.

[**Kuppelfunk herunterladen**](https://github.com/Nemo4030/Kuppelfunk/releases/latest) · [Fehler melden](https://github.com/Nemo4030/Kuppelfunk/issues/new/choose) · [Versionsverlauf](CHANGELOG.md)

## Was Kuppelfunk kann

- **Ein Programm für beide PCs.** Beim ersten Start beantwortest du eine Frage: Wird dieser PC gesteuert oder steuert er?
- **Koppeln mit einem Code.** Kein USB-Stick, kein Benutzerkonto, kein Server dazwischen.
- **Offline oder Internet.** Ein Schalter genügt. Auf „Internet“ teilt der steuernde PC zum Beispiel den Hotspot deines Handys, dann sind beide PCs online.
- **Auch zu Hause.** Hängen beide PCs am selben Router, verbinden sie sich darüber.
- **Einmal anmelden.** Auf Wunsch merkt sich Kuppelfunk die Windows-Anmeldung verschlüsselt auf deinem PC.
- **Sauber entfernen.** Kuppelfunk steht unter „Installierte Apps“ und stellt beim Entfernen die geänderten Windows-Einstellungen zurück, soweit es sie selbst geändert hat.
- **Signierte Updates.** Kuppelfunk installiert nur Versionen mit gültiger Signatur.

## Voraussetzungen

| | PC, der gesteuert wird | PC, der steuert |
|---|---|---|
| Windows | 10 oder 11 **Pro**, Education oder Enterprise, 64 Bit | 10 oder 11, 64 Bit, auch Home |
| WLAN | Adapter mit 2,4 GHz, der ein eigenes WLAN senden kann | Adapter mit 2,4 GHz, am selben Router genügt ein LAN-Kabel |
| Für „Internet“ | | Windows 11 ab 24H2 |

Windows Home lässt sich nicht fernsteuern. Das ist eine Vorgabe von Windows. Zusätzlich braucht jeder PC .NET Framework 4.8. In aktuellen Windows-Versionen ist es enthalten.

## So richtest du es ein

1. Lade `Kuppelfunk.exe` von der [Download-Seite](https://github.com/Nemo4030/Kuppelfunk/releases/latest). Die beiden anderen Dateien dort braucht nur die Updatesuche.
2. Öffne sie am PC, der gesteuert wird, und wähle **Dieser PC wird gesteuert**. Am Ende erscheint ein Kopplungscode.
3. Öffne dieselbe Datei am zweiten PC, wähle **Dieser PC steuert** und gib den Code ein.
4. Wähle **Verbinden**.

> **Hat der steuernde PC kein WLAN?** Dann treffen sich beide PCs über deinen Router. Die Einrichtung fragt danach und zeigt dir am gesteuerten PC die WLANs in der Nähe zur Auswahl. Ein LAN-Kabel geht auch.

**Windows warnt beim ersten Öffnen?** Kuppelfunk hat noch kein kostenpflichtiges Herausgeberzertifikat. Windows zeigt deshalb „Unbekannter Herausgeber“. Lade die Datei nur von dieser Seite. Du kannst sie vor dem Öffnen prüfen: Der SHA-256-Wert steht in `Kuppelfunk-Version.txt` neben dem Download.

```powershell
Get-FileHash .\Kuppelfunk.exe
```

## Sicherheit und Datenschutz

- Die Fernsteuerung nutzt Microsoft Remotedesktop. Kuppelfunk prüft vor jeder Verbindung, ob das Zertifikat zum gekoppelten PC gehört.
- Kopplung und Einstellungen bleiben auf deinen Geräten. Kuppelfunk sendet keine Nutzungsdaten.
- Der steuernde PC fragt nach dem Start bei GitHub nur ab, ob es eine neue Version gibt. Geladen wird ein Update erst, wenn du es auswählst.
- Behandle den Kopplungscode wie ein Kennwort. Veröffentliche ihn nicht, auch nicht auf Bildern in Fehlermeldungen.

Grenzen, die du kennen solltest: Das eigene WLAN nutzt WPA2. Startet der gesteuerte PC ohne Anmeldung, kommt hinein, wer ihn in die Hand bekommt. Eine unabhängige Sicherheitsprüfung gab es noch nicht. Eine Sicherheitslücke meldest du bitte [vertraulich](SECURITY.md).

## Gut zu wissen

Kuppelfunk stellt nur die Verbindung her. Es überwacht weder Montierung noch Kuppel, Kamera oder Wetter. Richte deine Anlage so ein, dass sie auch bei einem Verbindungsabbruch keinen Schaden nimmt.

## Rechtliches

Copyright © 2026 Nedim. Alle Rechte vorbehalten. Kuppelfunk ist keine Open-Source-Software. Dieses Projekt enthält nur das fertige Setup, nicht den Quellcode. Es gelten die [Nutzungsbedingungen](LICENSE.md), denen du bei der Installation zustimmst.

Windows und Microsoft sind Marken der Microsoft-Unternehmensgruppe. Kuppelfunk steht mit Microsoft in keiner Verbindung.
