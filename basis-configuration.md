[[images/Solax_BasisConfig.png]]

|Option| Description|
|:---|:---|
|Device Name|Name of Device, used also in MQTT Topic| 	
|MQTT Server IP|IP of MQTT Server|
|MQTT Server Port|Port of MQTT Server|
|MQTT Authentification: Username (optional)|only if authentication is required|
|MQTT Authentification: Password (optional)|only if authentication is required|
|MQTT Topic Base Path (example: home/inverter)|BasePath of MQTT Topic, -> BasePath/DeviceName/Measurement| 	
|benutze statische MQTT ClientID|after MQTT Reconnect the same Hostname will use|
|benutze dynamische MQTT ClientID|after each reconnect, a unique and different Hostname will use|
|Senden einer KeepAlive Message via MQTT (in sek > 10, 0=disabled)|transmit each x seconds an alive message|
|DebugMode (0 [off] .. 5 [max]|show debug output at serial monitor with different level of details|
|Solax Modbus ClientID (in hex) (Default: 01)|ClientID of your Solax Inverter, please check settings at your solax inverter |
|Modbus Baudrate (Default: 19200)|Modbus Baudrate of your Solax inverter, please check settings at your solax inverter|
|Interval for Datatransmission in sec (Default: 5)|measure and transmit each x second your live data|