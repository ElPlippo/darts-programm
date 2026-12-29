# Dart-Erkennung

Fertiges Programm für Linux-PCs mit drei USB-Kameras an der Dartscheibe. Hier liegt kein Quellcode.

## Installieren

Nötig sind ein 64-Bit-PC mit Debian 13 oder neuer, Firefox und Internet. Im Terminal ausführen:

    curl -fsSL https://github.com/ElPlippo/darts-programm/releases/latest/download/installieren.sh | bash

Danach auf dem Desktop das Symbol „Darts“ doppelklicken. Es schließt offene Firefox-Fenster und zeigt das Programm im Kioskmodus, Alt+F4 beendet ihn. Von anderen Geräten im selben Netz geht es im Browser über die Adresse des PCs und Port 8090.

Das Programm startet nach dem Anmelden von selbst im Hintergrund, die Seite öffnet sich dabei nicht. Soll sie nach jedem Start des PCs von selbst aufgehen, einmal `~/dart-erkennung/programm/aktuell/autostart.sh ein` ausführen, mit `aus` am Ende schaltet man es wieder ab. Bei jedem Start sucht es einmal nach einer neuen Version, lädt sie und startet neu. Einstellungen, Kalibrierung und Spielstände bleiben erhalten.

## Lizenz

Alle Rechte vorbehalten. Das Programm darf nur mit vorheriger schriftlicher Zustimmung benutzt werden, siehe [LICENSE](LICENSE). Die Lizenzen der enthaltenen freien Software stehen in `lizenzen.txt` im Programmordner.
