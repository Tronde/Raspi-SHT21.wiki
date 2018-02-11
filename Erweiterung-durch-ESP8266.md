# Optionale ESP8266-Erweiterung
Version 2 des Raspi-SHT21 lässt sich um weitere Sensoren zur Messung und Überwachung von Temperatur und Luftfeuchtigkeit erweitern. In diesem Projekt nutze dazu einen [ESP8266-Mikrocontroller](https://de.wikipedia.org/wiki/ESP8266) mit der [ESPEasy](https://en.wikipedia.org/wiki/ESP_Easy)-Firmware, an welchen ein [DHT22-Sensor](https://www.sparkfun.com/datasheets/Sensors/Temperature/DHT22.pdf) angeschlossen wird.

Das folgende Schaltbild zeigt einen Prototypen mit vier angeschlossenen DHT22-Sensoren:
![dht22-on-esp8266](https://www.my-it-brain.de/wordpress/wp-content/uploads/2017/06/NodeMCU_V3_with_4_DHT22_Sketch_Steckplatine.png)

Der ESP8266 überträgt die gemessenen Werte per HTTP-POST-Request an den Raspi-SHT21, wo sie vom `import.php`-Skript weiterverarbeitet werden.

Damit dies funktioniert, wird die Test-Firmware aus [Release v2.0-20180206](https://github.com/letscontrolit/ESPEasy/releases/tag/v2.0-20180206) auf dem ESPEasy installiert. Hinweise zur Installation finden sich auf der [ESPEasy-Projektseite](https://www.letscontrolit.com/wiki/index.php/ESPEasy#Get_started).