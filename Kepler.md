NOTE: This page is a work in progress. Details will be wrong, things will change. 

The Orvibo Kepler is a Kickstarter-funded gas and CO2 detector. It was built by a smaller team at Orvibo, as a "20% project" of sorts, to test if such a product would be economically viable. It must be, because you can now buy the unit at [GearBest](http://www.gearbest.com/access-control/pp_236317.html) for roughly $130 AUD / $95 USD

Reviews of the Android app are [mostly negative](https://play.google.com/store/apps/details?id=com.orvibo.kepler). My device (which was purchased from a disgruntled Kickstarter backer) accepts my WiFi details, but after 30+ attempts, I can't get the app to see the Kepler, despite the Kepler responding almost instantly to pings and replayed messages. iOS is the same -- 10 attempts on an iPhone 4s and no joy. 

The protocol has changed a fair bit compared to the S10 / S20 and AllOne devices:

* The header has remained similar, still requiring `6864` and a two bytes for packet length, but the command ID no longer follows (instead, it's a protocol type identifier, which seems to be "pk" or "dk").
* The last parts of the message are AES encrypted, and when decrypted, are JSON.
* The private key for decrypting messages is stored in the Kepler APK. Final versions of the code will require you to extract your own key due to legal reasons
* All communication takes place on port 9999
* MAC address is no longer present in the message. Seems to have been replaced by UID and serial number
* Serial number, which is present in almost (?) all messages (in the JSON part), is the current time, in milliseconds, with the first four digits removed. So if the current time in milliseconds is `1458392506765`, the Serial would be `392506765`
* UID seems to be based on Java's `HashSet()`, though my Java knowledge is spotty at best. I need to confirm this, but the Kepler might generate its own hash and send that to the client, and expect the client to use that hash until further notice.
* Some of the data is CRC'd, though working backwards to find out what is CRC'd (I suspect it's a context object, and possibly some JSON) is a nightmare. The CRC'd data seems to vary, so I believe it has something to do with the Serial, which is time based.
