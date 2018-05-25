# OTA Updates for Sensors

SwarmSense has OTA module to devices' firmware update. You can upload firmware for a specific sensor type and when the sensor requests for new firmware, this latest firmware will be delivered to the sensor.

While requesting for new firmware, sensor should send the current version in request params. SwarmSense has builtin support for MongooseOS OTA requests.