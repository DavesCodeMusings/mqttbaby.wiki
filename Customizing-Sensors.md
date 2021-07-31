This guide will help you get started customizing MQTT Baby with various sensors.

## Starting with a ping

Uploading the MQTT Baby sketch in its default configuration will give you a system that connects to an MQTT server on your WiFi network and publishes a ping every two minutes.

It looks like this:
```
Press any key to enter setup...........
Connecting to WiFi network portland.............OK
Obtained IP address: 192.168.0.42
Connecting to MQTT server at 192.168.0.19
Publishing to mqttbaby/system: Ping.
Connecting to MQTT server at 192.168.0.19
Publishing to mqttbaby/system: Ping.
```

It's not very exciting.

## Adding a DHT temperature and humidity sensor

