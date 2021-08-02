I2C sensors offer an easy hardware connection to the microcontroller, but sometimes getting them working in software can be problematic. The problem usually comes down to manufacturer quality control. With cheap senor boards, the I2C address may not be what's silk screened on the board or listed in the documentation (if there is documentation.)

The solution is to purchase from a reputable source like Adafruit. Or, buy the generic and scan the I2C bus to find it.

[i2c_scan](https://github.com/DavesCodeMusings/mqttbaby/blob/main/i2c_scan.ino) is a little sketch you can use to probe devices on the I2C bus. It works by making a connection to every possible address and reporting on which ones don't error out. Discovered addresses are listed via the serial connection at 9600 bps. 

The quickest way to find your mystery address is to attach only one device at a time and run the scan.