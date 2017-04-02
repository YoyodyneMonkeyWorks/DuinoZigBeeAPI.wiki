# DuinoZigBeeAPI

John Rucker, master wrangler of ones and zeros and all things that are ZigBee, winner of the SmartThings “Show Us Your SmartThings contest," posted in the Parallax forums on September 2014 a detailed write up on how to communicate with the SmartThings hub over ZigBee using a Propeller microcontroller and a Digi XBee module.

This project, which has no affiliation with John Rucker, is a port of his Parallax Spin code to the Arduino platform based on that posting.

References:
http://forums.parallax.com/discussion/157233/propeller-to-smartthings-communicating-with-the-zigbee-ha-public-profile

You will need:
* An Arduino. This has been tested on tested on the Arduino Uno, Duemilanove, Leonardo, and Mega 2560
* XBee shield, like this one from Seeed Studio available at https://www.radioshack.com/products/seeed-studio-xbee-shield?gclid=CJ3n_JnNhtMCFdgYgQodtgcICA
* An XBee S2 for one way communication to the XBee, or the S2C for two way communications. The reason for this is the S2C models provide for ZigBee binding which is necessary to bind the Arduino's XBee radio to the SmartThings' radio. This provides a means to address messages to the SmartThings Hub. This has been tested with Digi part number XBP24CZ7PIS-004 and with the Xbee Pro S2C XB24CZ7WIT-004. 