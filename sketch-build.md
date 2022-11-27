Folgende Schritte sind notwendig um den Sketch zu bauen.

Voraussetzungen:
* installiertes Visual Studio Code
* installierte PlatformIO Extension

Folgende Libraries müssen als Zip oder via "git clone" in ein Verzeichnis seiner Wahl installiert werden. Dieses Verzeichnis muss in der "platformio.ini" unter "ext_lib_path" eingetragen werden. 

|Name Library| URL|
|:---|:---|
|WiFiManager|https://github.com/tzapu/WiFiManager|
|PubSubClient|https://github.com/knolleary/pubsubclient|
|Arduino Json 6.x|https://arduinojson.org/v6/doc/installation/|
|Uptime|https://github.com/YiannisBourkelis/Uptime-Library|
|ESPHTTPUpdateServer|https://github.com/tobiasfaust/ESPHTTPUpdateServer|
|ArduinoQueue |https://github.com/EinarArnason/ArduinoQueue |
|ArduinoStreamUtils |https://github.com/bblanchon/ArduinoStreamUtils |

Im einfachsten einfach das library.zip aus dem letzten [Release](https://github.com/tobiasfaust/SolaxModbusGateway/releases) verwenden welches alle notwendigen Libraries enthält.