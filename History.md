
**Änderungen:**

0.4
- Versionserkennung ausgeschaltet
- Recover entfernt
- Läuft jetzt auch über englisches Webinterface
- Problem mit Anzeige von 3-stelliger Firmware-Version behoben

0.4.1
- dirty fix für Eumex 300ip/Speedport W501

0.4.3
- FBEditor an neue Weboberfläche angepasst (ab Firmware-Version XX.04.05)

0.4.4
- Bug in Verbindung mit 14.04.07-4002 behoben
- Version 0.4.4 erst ab Firmware >= 04.07 verwenden!

0.4.5-test
- Testversion (auch für SL)

0.4.7
- Fix for Speedport W501V

0.4.8
- Schalter NoChecks unter Einstellungen eingefügt. Damit wird die Überprüfung des Inhalts außer Kraft gesetzt.
Bei fehlerhaftem Inhalt startet die Box danach mit den Default-Einstellungen (192.168.178.1 usw.).
Funktioniert bei mir für 08.04.15 und 29.04.29, sowie mit W501V (ohne NoChecks)!

0.4.9
- Fehler in der Boxenerkennung gefixt. Es sollten jetzt auch wieder Boxen ohne FON gefunden werden.

0.5.0
- Zwei Fehler in Checksummenberechnung gefixt.
- Fix für Speedports.

0.5.1
- IP:port falls das Webinterface nicht auf Port 80 ist
- Boxinfo-Dialog repariert
- Funktioniert nicht für Firmwares > 04.76 mit Session-ID

0.5.2 beta
- Bitte nur mit Firmware > 04.74 verwenden
- Anpassung an AVM Session Management (Danke ans JFritz-Team)
- Code komplett überarbeitet, deswegen beta
- NoChecks Schalter deaktiviert und Checksummen Berechnung abgeschaltet -> Es kann nur noch mit NoChecks zurückgespielt werden
- Hinweisboxen überarbeitet

0.5.2 beta2
- Sollte auch wieder mit Firmwares ohne Session ID funktionieren.
- Java Version 1.5 wegen Problemen mit MAC OS X
- NoChecks Schalter immer auf ein

0.5.2
- Update auf Java 1.6

0.5.3
- Support für Firmwares XX.05.XX (nur bis 05.22)
- Support für alte Firmwares (XX.03.XX) entfernt

0.6
- neues Session-ID Login von Pikachu
- I18N Support begonnen
- automatisierter Build mit Ant (nur für Entwickler relevant)
- Bugfixes (https://github.com/olistudent/FBEditor/commits/master)

0.6.1
- NPE beim ersten Start ohne Konfiguration behoben

0.6.9
- Inoffizielles Release von pikachu für Java 1.6 (FBEditor Version 0.6.9)

0.7 (15.02.2014)
- Update auf Java 1.7
- Support für Fritz!OS 6 Firmwares (by pikachu)

0.7.2 (29.04.2014)
- Inoffizielles Release von pikachu
- Fixes by olistudent
- Fix checksum calculation
- Enable NoChecks switch after fixing checksum calculation
- add Spanish translation (by chilango79)
- Fixes filedialog cancel overwrote file
- Move out all files from jfritz packages
- Update Apache commons codec library to version 1.9

0.7.2.1 (26.12.2014)
- Inoffizielles Release von pikachu
- Fixes by olistudent
- Eine kleine Änderung beim Upload nur ab Firmware Version xxx.06.xx

0.6.9.6 (26.12.2014)
- Inoffizielles Release Testversion von pikachu
- Eine kleine Änderung beim Upload nur ab Firmware Version xxx.06.xx
- Fix checksum calculation
- Enable NoChecks switch after fixing checksum calculation
- add Spanish translation (by chilango79)
- Fixes filedialog cancel overwrote file
- Move out all files from jfritz packages
- Update Apache commons codec library to version 1.9
- Eingabe zum Kennwort der Sicherungsdatei im Menü Hinzugefügt

0.6.9.7 (19.04.2015)
- Inoffizielles Release Testversion von pikachu
- Eine kleine Änderung beim Upload nur ab Firmware Version xxx.06.xx
- Eingabe zum Kennwort der Sicherungsdatei im Menü Hinzugefügt
- Fix checksum calculation CRYPTEDBINFILE bin file

0.7.2.3 (10.05.2018)
- Inoffizielles Release 0.7.2.1c
- Inoffizielles Release von pikachu
- and Fixes by olistudent
- Add license file (gpl v2)
- Update auf Java 9 / 10
- Fix Java 9 / 10 Bug
- Improve the look and feel of the application (Mac only)
- Fix checksum calculation CRYPTEDBINFILE bin file

0.6.9.7 (26.06.2018)
- Inoffizielles Release 0.6.9.7h (0.6.9.15)
- Inoffizielles Release Testversion von pikachu
- and Fixes by olistudent
- Eingabe zum Kennwort der Sicherungsdatei im Menü Hinzugefügt
- Add license file (gpl v2)
- Update auf Java 9 / 10
- Fix Java 9 / 10 Bug
- Improve the look and feel of the application (Mac only)
- add Italian translation (by bovirus)
- [The Link of Italian Forum: IT - https://www.hwupgrade.it/forum/showthread.php?p=45619592#post45619592](https://www.hwupgrade.it/forum/showthread.php?p=45619592#post45619592)
- Neu erstellte Language Files wegen Anzeige Fehler bei Italien
- Manuelle einstellung der Language mit einem Editor über das File: FBEditor.properties.xml
- Menü Einstellungen: Checkbox -> Box Login Lua ab Firmware Version xxx.05.50
Default auf Lua gesetzt, bei alter Firmware vor Version xxx.05.50 das Häkchen entfernen
- Menü Einstellungen: Checkbox -> Einstellungsdialog bei jedem Programmstart Anzeigen
Den Einstellungsdialog gibt es jetzt noch nicht, kommt aber irgendwann noch,
stattessen werden hier vorerst noch die einzelnen Dialoge für IP/Passwort/Benutzer Angezeigt
- Prüft auf AVM -> 2 Factor Authentication(2FA) per Tr64upnp wenn Aktiviert ab Firmware xxx.06.80

0.7.2.8 (29.06.2018)
- Inoffizielles Release 0.7.2.1h
- Inoffizielles Release von pikachu
- Fixes by olistudent
- add Italian translation (by bovirus)
- [The Link of Italian Forum: IT - https://www.hwupgrade.it/forum/showthread.php?p=45619592#post45619592](https://www.hwupgrade.it/forum/showthread.php?p=45619592#post45619592)
- Neu erstellte Language Files wegen Anzeige Fehler bei Italien
- Manuelle einstellung der Language mit einem Editor über das File: FBEditor.properties.xml
- Menü Einstellungen: Checkbox -> Box Login Lua ab Firmware Version xxx.05.50
Default auf Lua gesetzt, bei alter Firmware vor Version xxx.05.50 das Häkchen entfernen
- Menü Einstellungen: Checkbox -> Einstellungsdialog bei jedem Programmstart Anzeigen
Den Einstellungsdialog gibt es jetzt noch nicht, kommt aber irgendwann noch,
stattessen werden hier vorerst noch die einzelnen Dialoge für IP/Passwort/Benutzer Angezeigt
- Prüft auf AVM -> 2 Factor Authentication(2FA) per Tr64upnp wenn Aktiviert ab Firmware xxx.06.80

0.7.2.11 (28.07.2020)

- Inoffizielles Release 0.7.2.1k
- Inoffizielles Release von pikachu
- Pre-Release for Firmware 7.20
- Fixed checksum for Firmware 7.20
- Updated italian translation
- Updated all Language Files
- Version in main caption
- Fixed checksum when trailing 0 is missing
- New Dialoge for IP/Username/Password/Password for Configfile

0.6.9.7 (28.07.2020)

- Inoffizielles Release 0.6.9.7k (0.6.9.18)
- Inoffizielles Release Testversion von pikachu
- Pre-Release for Firmware 7.20
- Fixed checksum for Firmware 7.20
- Updated Italian Translation
- Updated all Language Files
- Version in main caption
- Fixed checksum when trailing 0 is missing
- New Dialoge for IP/Username/Password/Password for Configfile
