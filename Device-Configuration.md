Parameters for customizing the hardware configuration, such as which types of sensors are attached and which pins they use, are specified with #include and #define statements within the source code. Open mqttbaby.ino and you will find everything just below the license text. Recompiled the sketch and upload to the device.

Network parameters and credentials used to customize the device for a particular location are configured using an interactive menu through the serial port. Connect a USB cable between the 8266 and a PC. Open the appropriate port in the Arduino Serial Monitor or a program like PuTTY. The default baud rate is 9600. Start or reset the 8266.

## Hardware Configuration

Currently there is built in support for the DHT22 temperature and humidity sensor and the BMP280 temperature and barometric pressure sensor.

The DHT22 sensor requires the following:
* DHT Sensor library from Adafruit. This also adds the Adafruit BusIO library as a dependency.
* Setting the HAVE_DHT macro with: #define HAVE_DHT true
* Setting parameters like DHT_TYPE and DHT_PIN to match your hardware configuration.
* And, an include statement: #include <DHT.h>, which should already be in the code.

The BMP280 requirements are:
* The BMP280 library from Adafruit.
* Setting the HAVE_BMP macro with: #define HAVE_BMP true
* Setting the I2C address of the device with #define BMP_I2C_ADDR (0x76); where 0x76 is the address.
* And, of course: #include <Adafruit_BMP280.h>

The functions to query these sensors and publish the readings to MQTT are already included as `publishDHT()` and `publishBMP()`. If you're adding a custom sensor, you'll need to write your own function. Details can be found under the wiki topic of [Customizing Sensors](https://github.com/DavesCodeMusings/mqttbaby/wiki/Customizing-Sensors#writing-your-own)

### Deep Sleep

The ESP8266 is capable of deep sleep during the time it is not updating sensors. Enabling deep sleep requires minor hardware and software configuration to get it working:
1. Connect a jumper wire between the WAKE pin and the RST (reset) pin. Most boards will label these as D0 for WAKE and RST for reset, but double check your pin diagram.
2. Configure the sketch to use deep sleep with the macro definition: #define WAKE_WIRE true

Remember to remove the jumper wire when flashing a new sketch to the device, otherwise you will get an error when opening the COM port. Alternatively, if your board has a button labeled FLASH, you may hold it down while the sketch is uploading. It's usually to one side of the USB port. Not all boards have a FLASH button.

## Accessing the Device Configuration Menu

The menu system behaves similar to a PC BIOS configuration. There is a short delay in which pressing a key will access the configuration menu instead of a normal start up. The configuration menu also appears after the sketch is first flashed to the device and there is no configuration present.

It looks like this on a serial console:

```
Press any key to enter setup....

Device Setup
(1) Device ID:                  mqttbaby
(2) WiFi SSID:                  ssidname
(3) WiFi password:              cleartextpassword
(4) MQTT IP address:            192.168.1.19
(5) MQTT port:                  1883
(6) MQTT user:                  mqtt
(7) MQTT password:              cleartextpassword
(8) Update interval (minutes):  1
(0) Save and exit.
Parameter?
```

Pressing a number will prompt for a new value corresponding to the selection. For example pressing 3 will prompt for a new WiFi password.

```
Parameter? 3
New value: MySuperSecretPassword
```

> When using a terminal emulator like PuTTY instead of the Arduino Serial Monitor, you won't see the characters being typed unless you set Local Echo to Force On.

Pressing enter will return you to the menu where the new value will be displayed.

```
(1) Device ID:                  mqttbaby
(2) WiFi SSID:                  ssidname
(3) WiFi password:              MySuperSecretPassword
(4) MQTT IP address:            192.168.1.19
(5) MQTT port:                  1883
(6) MQTT user:                  mqtt
(7) MQTT password:              cleartextpassword
(8) Update interval (minutes):  1
(0) Save and exit.
Parameter?
```

When you are happy with the configuration, press 0 to save it. The device will continue the startup process using the new parameters.

## Understanding the Parameters

Most of the parameter names make the acceptable parameter values self-explanatory. WiFi SSID and WiFi password are obviously the name of your network's WiFi connection and the passphrase used to authenticate. But some of the others are less common and deserve some detail.

**Device ID** is the name given to the 8266. It's similar to a hostname and should be unique for your network. It is used as the start of any MQTT topics. For example, if you configure a Device ID of mqttbaby and a DHT22 temperature sensor, you will see topics of `mqttbaby/temperature/fahrenheit`, `mqttbaby/humidity/percent`, and `mqttbaby/heatindex/farenheit` being sent to your MQTT server.

**MQTT IP** address is just that, the IP address of your MQTT server. You must use an IP address, not a hostname. There are no DNS lookup capabilities to translate the hostname into an IP.

**MQTT port** is usually safe to leave at the default of 1883, unless your server uses a different port number.

**MQTT user** and **MQTT password** are the credentials used to log into your MQTT server.

**Update interval** is the number of minutes to wait between sensor updates. The default is 5 minutes. The time it takes to read sensors, connect to WiFi and MQTT is taken into account and the updates should occur at regular intervals as specified.

## Other Considerations

Do not use the backspace key when configuring parameters using terminal emulators like PuTTY. If you make a mistake, press enter and then select the parameter to edit it again. Otherwise, you will end up with the mistake and the backspace character as part of the input. For example, what may look like `MyPassword` is actually stored as `MyO^HPassword` if you happened to miss the `P` key and hit `O` instead, and then press `backspace` to try and fix it. It will look fine when the terminal emulator displays it, making the typo hard to catch.

Also keep in mind that all of configuration parameters are displayed and stored in clear text. This is usually not a problem when you can guaranty the physical security of the device, but it is something to be aware of.
