`FEATURES `
`- Importieren/Exportieren der Konfiguration`
`- Editieren der Konfiguration`
`- Abspeichern der Export-Datei`
`- Automatisches korrigieren der Checksumme`
`- Programm sollte mit allen FritzBox Versionen (>=03.62) laufen`

`INSTALLATIONSANWEISUNG `
`1. Java JRE herunterladen und installieren ([URL="http://java.sun.com/javase/downloads/index.jsp"]Link[/URL])`
`2. FBEditor.jar doppelklicken oder mit java -jar FBEditor.jar aufrufen `
`3. Es dauert ein paar Sekunden bis das Programm die Firmware-Version `
`der Box verifiziert hat, dann werden auch die deaktivierten Menüpunkte aktiv.`
`(Es wird keine Telnet-Verbindung benötigt!)`

`BEKANNTE BUGS`
`- Manchmal startet die Box nach dem Einspielen einer Konfiguration nicht neu. `
`Dann hilft nur noch Stecker raus.`
`- Der OEM lässt sich nicht ändern (Geht übers Webinterface auch nicht).`

`WEITERES`
`- Ich übernehme keine Haftung für kaputte Boxen!!!`

MfG Oliver

Änderungen:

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
- neues Session-ID Login von Pikatchu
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
