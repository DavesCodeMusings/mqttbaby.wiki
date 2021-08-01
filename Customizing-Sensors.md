This guide will help you get started customizing MQTT Baby with various sensors.

## Starting with a ping

Uploading the MQTT Baby sketch in its default configuration will give you a system that connects to an MQTT server on your WiFi network and publishes a ping every five minutes.

It looks like this:
```
Press any key to enter setup...........
Connecting to WiFi network myssid.............OK
Obtained IP address: 192.168.0.42
Connecting to MQTT server at 192.168.0.69
Publishing to mqttbaby/system: Ping.
Connecting to MQTT server at 192.168.0.69
Publishing to mqttbaby/system: Ping.
```

It's not very exciting.

## Using built-in sensors

The MQTT Baby sketch can be configured for a DHT22 (or DHT11) temperature / humidity sensor and a BMP280 barometric pressure and temperature sensor with a few simple hardware connections and changing some #define statements. See the [Device Configuration page](https://github.com/DavesCodeMusings/mqttbaby/wiki/Device-Configuration#hardware-configuration) for more on using these sensors.

You may also add your own sensors. What follows is a detailed description of how the DHT sensor code was added. Using this example and the mqttbaby.ino sketch, you should be able to add code for any sensor that is supported on the ESP8266 hardware.

## Adding a DHT temperature and humidity sensor

The goal of MQTT Baby is to provide a framework for gathering sensor data a publishing it to MQTT topics. The commonly used DHT22 is supported with a built-in function called `publishDHT()`.

Here it is in its entirety:

```
void publishDHT() {
  DHT dht(DHT_PIN, DHT_TYPE);
  char buffer[16];  // Used temporarily to convert floating point readings to strings.
  
  Serial.println("Reading DHT sensor data.");
  dht.begin();
  delay(2000);  // Wait for sensor to gather data.

  float temperature = dht.readTemperature(DHT_FAHRENHEIT);
  snprintf(buffer, sizeof buffer, "%3.2f", temperature);
  publish("temperature", buffer);

  float humidity = dht.readHumidity();
  snprintf(buffer, sizeof buffer, "%3.2f", humidity);
  publish("humidity", buffer);

  float heatindex = dht.computeHeatIndex(temperature, humidity, DHT_FAHRENHEIT);
  snprintf(buffer, sizeof buffer, "%3.2f", heatindex);
  publish("heatindex", buffer);
}
```

It's not much more complex than the DHT example sketch provided with the Adafruit DHT library. In fact, rather than sending the readings to `Serial.println()`, they're sent to `publish()`.

The `publish()` function takes two arguments. The first is a 'sub-topic', a portion of the overall MQTT topic string. The second is the message itself.

So instead of something like this on the serial monitor:

```
Temperature: 75.38
Humidity: 58.70
Heat Index: 75.38
```

You'll see:

```
Reading DHT sensor data.
Connecting to MQTT server at 192.168.0.69
Publishing to 8266dev/temperature: 75.38
Publishing to 8266dev/humidity: 58.70
Publishing to 8266dev/heatindex: 75.38
```

The `publish()` function makes sure there's a connection to the MQTT server, which in turn makes sure there's a connection to WiFi. So all any sensor reading function has to do is call `publish()`.

In the example above, the system is configured with a Device ID of 8266dev. Any system listening to the MQTT topic will see something like this (taken from the Home Assistant MQTT integration):

```
Message 0 received on 8266dev/temperature at 12:37 PM:
75.38
```

It's relatively easy to take an example sketch for a sensor and adapt it to a function for MQTT Baby. The only real challenge is converting the data to a string for MQTT.

>### A Note About Data Types
>
> C and C++ are picky about data types when compared to other languages. One cannot simply assign a float variable to a string and have it automatically converted. With C you have to be more deliberate.
>
> The line `snprintf(buffer, sizeof buffer, "%3.2f", temperature);` (and the similar ones for humidity and heat index) do just that. `snprintf()` behaves like the familiar `printf()` function in terms of formatting variables. But rather than formatting for display, they are sent to a string. (In this case, it's `char buffer[16]` declared toward the top of the function.) `snprintf()` also has the advantage of limiting the number of characters in the output. This stops it from accidentally overflowing.
>
> The `%3.2f` is what's called a format specifier. The 3 is for the number of digits before the decimal, the .2 means 2 decimal places, and the f is for floating point variables. A quick search on 'C printf format specifier' will help with other data types.

## Using the New Function

Once a new function is created, it has to be called in the `loop()` part of the sketch. The code where that happens looks like this:

```
// Take readings from any attached sensors and publish data.
if (MQTT_PING) publishPing();
if (HAVE_DHT) publishDHT();
```

It could work just as well without the if:

```
// Take readings from any attached sensors and publish data.
publishPing();
publishDHT();
```

Adding the `if (HAVE_DHT)` allows controlling the function call by setting a macro. In this case it's `#define HAVE_DHT true` at the top of the sketch. Don't have a DHT sensor connected? Set it to false and the function call will be skipped. Or, if you'll never be attaching a DHT sensor to your 8266, you can just remove the function definition entirely. The reason for including it in the base code is to serve as an example as much as anything.

There are also other `#define` statements that set parameters for the sensor, such as the data pin it's attached to and the particular model of DHT.

## Writing Your Own

Using the example code for your sensor and the `publishDHT()` function included in MQTT Baby, you should be able to write a function to take data from almost any sensor and publish it to MQTT.

Here's a checklist of tasks:

1. Install any necessary libraries with the Arduino IDE Library Manager.
2. Test the new sensor with an example sketch provided with the library.
3. Use the example sketch as a reference while you create a function to read the sensor and send output to MQTT Baby's `publish()` function.
4. Add the necessary `#include` definitions to the sketch.
5. Add any `#define` statements needed to configure the sensor library function call.
6. Add a `#define HAVE_SENSOR true` and a corresponding `if (HAVE_SENSOR) publishSensor();` line in the main loop.
7. Monitor serial debug output and listen to the sensor's topic with an MQTT listener.

