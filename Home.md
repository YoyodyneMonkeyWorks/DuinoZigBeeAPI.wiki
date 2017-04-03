# DuinoZigBeeAPI

John Rucker, master wrangler of ones and zeros and all things that are ZigBee, winner of the SmartThings “Show Us Your SmartThings contest," posted in the Parallax forums on September 2014 a detailed write up on how to communicate with the SmartThings hub over ZigBee using a Propeller microcontroller and a Digi XBee module.

This project, which has no affiliation with John Rucker, is a port of his Parallax Spin code to the Arduino platform based on that posting.

References:
http://forums.parallax.com/discussion/157233/propeller-to-smartthings-communicating-with-the-zigbee-ha-public-profile
***
You will need:
* An Arduino. This has been tested on tested on the Arduino Uno, Duemilanove, Leonardo, and Mega 2560
* XBee shield, like this one from Seeed Studio available at https://www.radioshack.com/products/seeed-studio-xbee-shield?gclid=CJ3n_JnNhtMCFdgYgQodtgcICA
* An XBee S2 for one way communication to the XBee, or the S2C for two way communications. The reason for this is the S2C models provide for ZigBee binding which is necessary to bind the Arduino's XBee radio to the SmartThings' radio. This provides a means to address messages to the SmartThings Hub. This has been tested with Digi part number XBP24CZ7PIS-004 and with the Xbee Pro S2C XB24CZ7WIT-004.
***
Setup:
* You will need to to set some initial parameters in the XBee. The Digi XCTU application is normally used for this. You can download it from here: https://www.digi.com/products/xbee-rf-solutions/xctu-software/xctu#productsupport-utilities. You will need a means of connecting the XBee to your USB port while using XCTU with something like the Sparkfun Xbee Explorer (https://www.sparkfun.com/products/11812) or the Adafruit USB XBee Adapter (https://www.adafruit.com/products/247) Note: The Adafruit product does not have a reset switch, which can be handy. With either product, you will also need an appropriate USB cable. Alternatively, you can get by without an USB adapter by running this sketch while using XCTU:
```
    #include <SoftwareSerial.h>
    #if !defined (__AVR_ATmega32U4__) && !defined (__MK20DX128__)
      SoftwareSerial Serial1(2, 3); // Pins that you have connected your XBee's TX & RX to, if not using an Arduino Leonardo or Mega 2560
    #endif   
    // After this sketch is uploaded, place a jumper between the Aruino's reset pin and 3.3v to keep the Arduino from resetting when the port is opened.
    void setup()
    {
      // Open serial communications and wait for port to open:
      Serial.begin(9600);
      Serial1.begin(9600);        // set the data rate for the second serial port (Serial1)
      while (!Serial){delay(1);}; // wait for serial port to connect. Needed for native USB port only
    }
    void loop()
    {
      if (Serial.available()) Serial1.write(Serial.read());
      if (Serial1.available()) Serial.write(Serial1.read());
    }
```
* Use the XTCU program to load and write the parameters found in the .XML config file located in the 'Extras' folder of the ZigBee_HA example. Technically, you could have your sketch make all these settings using "AT" commands, but most people find it easier using XTCU for the one time this is needed. Here are the settings for the XBee 2S:
```
ZS=2 (ZigBee Stack Profile = ZigBee-PRO)
NJ=5A (Node Join Time = 90 seconds)
NI=Arduino (Node Identifier)
NO=3 (Node Discovery)
EE=1 (Encryption = enabled)
EO=1 (Encryption Options = Acquire / Transmit network security key unencrypted during joining)
KY=5A6967426565416C6C69616E63653039 (Encryption Key for Home Automation)
D7=0 (CTS flow control = disabled) 
AP=1 (API Mode = enabled)
AO=3 (API Output Mode = Received RF data formatted as Explicit Rx-Indicator plus unsupported ZDO request passthru)
PR=1FFF (Pull-up Resistor Bitfield = Pull up enabled on all pins)
PD=1FBF (Pull-up/down Direction = Pin 9, DTR/Sleep_Rq/DIO8 pulled down) 
```



