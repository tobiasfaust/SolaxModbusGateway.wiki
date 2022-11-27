[[images/Solax_ModbusItemConfig.png]]

On this page you are able to activate or deactivate all modbus items that you need. 
For example, if you don´t use pv string 2, you should disable all items whose belong to pv string 2 because live data of those are 0 anytime.

This configuration affects mqtt transmission. ONly activaded items will transmit via mqtt.
Another affect is a live webupdate of each activated item on this page every 5 seconds. If an update occurs, the color of value will be switch from black to red. 

If you reload the whole page, all items (inclusive disabled items) are showing their current data. 

|Option| Description|
|:---|:---|
|Active| Switch to activate or not|
|Name| Name of available Modbus Item for your selected Inverter|
|Wert| Current value of live data|
