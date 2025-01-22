# suggested way to create a new Inverter or figure out new items for your inverter

The best way is, if you get some responsedata  with one of the existing Invertertypes (Solax-X1 or Growatt-SPH or something else). Its not important to get correct items, its important to get a positive response with any data.  
If this way was successful, please jump to chapter "find out live data". Otherwise please continue with next chapter.

## preparing for a new unknown inverter
you can use vscode with platformio or as the simplest way [gitpod](build-with-gitpod)

Create a new json file locally, based on following template:
<pre>
{
  "Demo-Inverter": {
      "config": {
        "author": "YourName",
          "RequestLiveData": [[ "#ClientID", "0x04", "0x00", "0x00", "0x00", "0x77" ]],
          "RequestIdData": [[ "#ClientID", "0x03", "0x00", "0x00", "0x00", "0x14" ]],
          "ClientIdPos": 0,
          "LiveDataErrorPos": 1,
          "LiveDataErrorCode": "0x84",
          "IdDataErrorPos": 1,
          "IdDataErrorCode": "0x83"
      },
      "data": {
          "livedata": [
              {
                  "position": [ 3, 4 ],
                  "name": "GridVoltage",
                  "realname": "Grid Voltage",
                  "datatype": "float",
                  "factor": 0.1,
                  "unit": "V"
              }
          ]
      }
  }
}
</pre>
1. replace data in "config" section with your Request-Hex-Strings (based on your modbus API documentation) and the other parameters in the config section 
1. verify the whole json at [jsonlint.com](https://www.jsonlint.com)
1. upload the new file (or update an existing one) at "Files" page, reboot once, select the new inverter at "Modbus Config" page and monitor serial output. Please don´t forget to switch debugmode at least to 4

[[images/Solax_RawData.png]]

## find out live data get new items
On page "Raw Data" you will find the latest answer from your Inverter for your reference or to calculate new items.

1. In WebGUI, page Raw Data, you should see the same hex-String output as in your example sketch
1. choose your data (ID-Data or Live Data)
1. choose what you are looking for: a string or a integer value
1. find our right data positions of your preferred values according your inverter modbus protocoll documentation
1. please keep in mind, the first 3 hex are headers, don`t count it while comparing it with your documentation
1. move your mouse over the rawdata area and click on the right position. You can check the converted string- or integer value in the tooltip.
1. the selected position will take over in position input field below. 
1. after you selected all position of this item, click on the button "test it"
1. the complete converted hexstring will appear next to the button.
1. if you are satisfied, please add a new item box into the JSON, please refer example below 

If you didn´t find your searched value, it can be a good idea to change the value of "RequestLiveData" to enhance the hexdata or to add a new request with a new area.  

**If you have a full working new or enhanced section, please contact me by creating a new issue in github to add this in my repo for sharing this to all**

[[images/Solax_RawData_2.png]]

### Example
Growatt Inverter, you are looking for the item "GridFrequency" in live-data, GridFrequency is at position 37 in Growatt modbus documentation, datatype is uint16  

1. uint16 means 2 Bytes
1. (position) 37 x 2 (byte) = (position) 74
1. (position) 74 + 3 (byte header)) = (position) 77
1. look in Rawdata at position 77 and 78
1. you will find like this: <code>0x14</code> and <code>0x84</code>
1. Please use [bin-dez-hex-umrechner.de](https://bin-dez-hex-umrechner.de/)
1. <code>0x14, 0x84</code> = (hex) <code>1484</code> = (decimal) <code>4996</code>
1. in documentation, factor is 0.1Hz
1. <code>4996</code> = <code>49,96Hz</code>
1. add this as new item in section "livedata"

<pre>
{
"position": [77, 78],
"name": "GridFrequency",
"realname": "Grid Frequency",
"datatype": "float",
"factor": 0.01,
"unit": "Hz"
},</pre>