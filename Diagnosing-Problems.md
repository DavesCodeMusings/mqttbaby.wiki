There are two methods for determining proper device operation and figuring out what's wrong when things don't work as expected:

* The built-in LED
* Serial output

## The Built-In LED

In general, the LED will blink when a task is being performed and turn off when that task is complete. If the LED is on for more than a few seconds, it generally indicates a problem. The exception is a 10 second delay at start up.

A normal start-up sequence looks like this:
1. The LED turns on and remains on while the option to enter the configuration menu is presented. This takes 10 seconds.
2. The LED turns on when sensor data is being collected and turns off when finished.
3. The LED will blink when a connection to the WiFi network is being made. It will stop once the connection is established.
4. The LED will pulse briefly when messages are sent to the MQTT server and will turn off when done.

## Serial Output

Attaching a USB cable between the 8266 and a PC will result in the display of informational and debugging messages. Normal start-up and running looks like the example below.

```
Press any key to enter setup...........
Connecting to WiFi network myssid.......OK
Obtained IP address: 192.168.0.42
Connecting to MQTT server at 192.168.0.69
Publishing to mqttbaby/system: Ping.
Connecting to MQTT server at 192.168.0.69
Publishing to mqttbaby/system: Ping.
```

Normally, there will be a repetition of the Connecting to MQTT and Publishing messages. If there are any problems, there will be error messages on the serial console.

Here's an example of normal data collection from a DHT temperature and humidity sensor:

```
Press any key to enter setup...........
Reading DHT sensor data.
Connecting to WiFi network labnet.......OK
Obtained IP address: 192.168.0.48
Connecting to MQTT server at 192.168.0.69
Publishing to 8266dev/temperature: 76.82
Publishing to 8266dev/humidity: 55.90
Publishing to 8266dev/heatindex: 76.83
``` 