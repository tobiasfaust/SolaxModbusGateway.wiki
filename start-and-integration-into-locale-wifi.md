After flashing the firmware (see chapter 5), ESP32 starts in Accesspoint mode with Accesspoint name "Solax". Please do not be alarmed if AP mode is not activated immediately. It can take up to 5 minutes until a missing WIFI is detected and the AP mode is started.
 

Connect to that AP with password **MbMQTTGtw**. The Login Screen of ESP32 is accessable with http://192.168.4.1. Please select your WLAN there.  
Please check reference to WIFIManager (https://github.com/tzapu/WiFiManager) too.

[[images/wifimanager.png]]

After successful connect to your WLAN, please check the ESP IP in your local WLAN Router and call it in your Webbrowser. 

[[images/Solax_Status.png]]