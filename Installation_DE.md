**Kurzanleitung ED4scan-Installation**

1. [Arduino IDE herunterladen](https://www.arduino.cc/en/Main/Software) und installieren, starten und wieder schließen (zur ersten Initialisierung / Anlage der IDE Pfade / Dateien).

2. Den [ED4scan-Code von Github herunterladen](https://github.com/MyLab-odyssey/ED4scan) und in entsprechende Verzeichnisse bewegen:

	Bei Windows und OS X erstellt die Arduino-Software, **nach der Installation und dem ersten Start**, ein „Arduino“-Verzeichnis im „Dokumente“-Ordner des jeweiligen Nutzers. Darin bitte die Daten von Github so ablegen:<p align="left">
	<img  src="pictures/ED4scan_folder_structure.png" />
	<p/>

3. Die Arduino-Entwicklungsumgebung (IDE) wieder starten **und sich damit vertraut machen!**

  Zum Beispiel für einen ersten Test den „Blink“-Sketch (Sketch = kleines Testprogramm) laden:
  - Datei > Beispiele > 01. Basics > Blink
  - Dann den Arduino per USB-Kabel mit dem Rechner verbinden und im IDE anmelden:
  - Werkzeuge > Board > Arduino/Genuino Uno anwählen
  - Werkzeuge > Port auf den COM-Port (Win) oder /dev/… (Linux, OS X) setzen.
	<p align="left">
	<img  src="pictures/Arduino_IDE.png" />
	<p/>

  Den Sketch ("Blink") kompilieren und hochladen (1). Blinkt die LED am Board? Wurden Fehler gemeldet?

4. `ED4scan.ino` öffnen (Datei > Sketchbook > sketches > ED4scan > ED4scan)

5. In der Datei `_OBL_dfs.h` die Konstante `boolean const FASTCHG = false;` für den Ladertyp anpassen (`false` für den 7kW Lader und `true` für die 22kW Option). Programm kompilieren und auf den Arduino hochladen.

6. Als ersten Test den seriellen Monitor (2) starten. **(Zeilenumbruch (CR) und Baudrate 115200 überprüfen / einstellen).**

	Wenn die Ausgabe `Connect to OBD port - Waiting for CAN-Bus` erkennbar ist, das CAN-Shield mit dem ODB-Port verbinden. Wenn eine Verbindung besteht wird `CONNECTED` (= verbunden) angezeigt und eine Statusübersicht dargestellt. Nun können weitere Abfragen mittels Befehlseingabe (oberste Eingabezeile im seriellen Monitor) ausgeführt werden.

<p align="left">
<img  src="pictures/ED4scan_Arduino_IDE_serial_monitor.png" />
<p/>
