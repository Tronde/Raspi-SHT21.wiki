# Raspi-SHT21 Version 2

Der Raspberry Pi ist ein kleiner und kostengünstiger Einplatinencomputer. Über seine frei programmierbare GPIO-Schnittstelle lassen sich LEDs, Displays, Sensoren und andere Geräte ansteuern. Raspi-SHT21 ist ein Projekt, mit dem sich der Pi in einen Sensor zur Messung von Luftfeuchtigkeit und Temperatur verwandeln lässt. Die Version 2 dieses Projekts basiert auf der Software [SHT21-V1.0.zip](http://emsystech.de/download/SHT21-V1.0.zip) von Martin Steppuhn.

## Funktionen
* Messung und Überwachung von Temperatur (-40 - 125°C) und Luftfeuchtigkeit (0 - 100% relative Luftfeuchtigkeit), z.B. in:
 * Serverräumen
 * Terrarien
 * Kühlräumen
 * Büro- und Wohnräumen
 * Bienenbrutschränken
 * Gartenlauben
 * etc.
* Speicherung der Messwerte in einer Round-Robin-Datenbank (Ringpuffer)
* Visualisierung der Verlaufswerte als Diagramm im Webbrowser
* Überwachung auf Einhaltung konfigurierbarer Grenzwerte
 * E-Mail-Alarmierung bei Überschreitung der Grenzwerte
 * Nagios-Plugin zur Einbindung in ein vorhandenes Monitoring

## Systemvoraussetzungen
Für den Aufbau eines Raspi-SHT21 werden die folgenden Komponenten benötigt:
1. Ein [Raspberry Pi](https://de.wikipedia.org/wiki/Raspberry_Pi) Model B mit 512 MB RAM,
1. eine [SDHC SD-Karte](https://de.wikipedia.org/wiki/SD-Karte) mit mindestens 4 GB Speicherkapazität,
1. ein Netzteil/Ladegerät für Micro USB mit 1,5 - 2A
1. ein [SHT21 Breakout Board](http://emsystech.de/produkte/feuchtigkeitssensor-sht21/) mit [Verbindungskabel](http://emsystech.de/produkte/feuchtigkeitssensor-sht21/raspberry-sht21-kabel/)
1. _Optional:_ Ein Gehäuse für den Raspberry Pi

Raspi-SHT21 Version 2 setzt das Betriebssystem [Raspbian Stretch](https://www.raspberrypi.org/downloads/raspbian/) voraus. Für Raspbian Jessie kann Raspi-SHT21 Version 1.5.0 oder einer der Vorgänger verwendet werden.

Für den Betrieb werden ein Webserver und ein PHP-Interpreter benötigt. Wird der Raspberry Pi nicht bereits für andere Projekte verwendet, kann das mitgelieferte Skript `setup.sh` verwendet werden, um das Projekt mit allen Abhängigkeiten zu installieren. Andernfalls bietet der Abschnitt "Manuelle Einrichtung" Hinweise, wie der der Raspi-SHT21 eingerichtet werden kann, wenn schon ein Webserver auf dem Raspberry Pi läuft.

## Beispielaufbau eines Raspi-SHT21
![example-raspi-sht21](https://www.my-it-brain.de/wordpress/wp-content/uploads/2018/02/Wz_Aufbau-Raspi-SHT21.jpg)
![attach-sht21-to-raspi](https://www.my-it-brain.de/wordpress/wp-content/uploads/2018/02/Wz_Anschluss-Raspi-SHT21.jpg)

## Installation und Einrichtung des Raspi-SHT21 v2
Eine Anleitung zur Installation des Raspi-SHT21 v2 mit Hilfe des Setup-Skripts findet sich in der Datei `README.md`, welche sich jeweils im Versions-Branch und den Archiv-Dateien, welche unter [https://github.com/Tronde/Raspi-SHT21/releases](https://github.com/Tronde/Raspi-SHT21/releases) heruntergeladen werden können.

### Hinweise zur manuellen Einrichtung des Raspi-SHT21

Läuft bereits eine Webanwendung auf dem Raspberry Pi, kann das Skript `setup.sh` nicht zur automatischen Einrichtung verwendet werden, da andernfalls eine vorhandene Konfiguration beschädigt wird.

Dieser Abschnitt muss noch erstellt werden. Wenn Sie auf diese Hinweise angewiesen sind, schreiben Sie mir bitte eine Nachricht. Ich werde dann versuchen, die Informationen zeitnah zu ergänzen.