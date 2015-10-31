Welcome to the Andriod_Gyro_App wiki!

This application (Andriod_Gyro_App) is sending the gyroscope's and accelerometer's data from mobile phone to desktop application (JavaClient_for_Android_Gyro_App) via TCP/IP connection.

The package format (36 bytes) : 

* 0 byte - package length (type is int),
* 1-2 bytes [size is 2 bytes] - sensor id (short, 0x1A9 for gyroscope's data, 0x1AA for accelerometer's data), 
* 3-10 bytes [8 bytes] - timeStamp in nanosecond (Long), generally it is an uptime (is from 1970 or from your Android OS creation date/time, accordingly to stackoverflow and other post it depends on your mobile phone),
* 11-18 bytes [8 bytes] - x - coordinate of gyroscope or accelerometer (Double), 
* 19-26 bytes [8 bytes] - y - coordinate of gyroscope or accelerometer (Double),
* 27-34 bytes [8 bytes] - z - coordinate of gyroscope or accelerometer (Double),
* 35 byte [1 byte] - checksum (XOR of all previous bytes data).
