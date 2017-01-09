# WiFi Clock

## Wirelessly networked wall clocks that keep perfect time.

### Summary

Many public venues -- train stations, airports, hospitals and schools, to name a few -- are equipped with wall clocks. It goes without saying that it's very important that the clocks all display the correct time and the same time. To this end, these so-called slave clocks are wired to a single master clock that sends electrical impulses to the slave clocks. These impulses drive an electro-mechanical movement inside the slave clock that advances the hands. The same impulses can also be used to drive a digital slave clock. The WiFi Clock aims to do the same, but without the dedicated wiring, and if so desired, without the master clock. Thanks to WiFi, which is ubiquitous these days, the WiFi Clocks keep themselves perfectly synchronised, thanks to a GPS time source or highly-accurate time servers on the Internet.

### Technical description

The WiFi Clock has the LinkIt Smart 7688 Duo development board at its core. The LinkIt Smart 7688 Duo development board has a MediaTek MT7688AN Wi-Fi SoC (MPU) and an Atmel ATmega32U4 (MCU). The MPU supports the OpenWrt Linux distribution, while the MCU runs sketches developed with the popular Arduino IDE. The MPU and MCU communicate with one another over a UART connection.

The WiFi Clock also features a slave clock, either a purpose-built electromechanical clock or a modified quartz wall clock. Although essentially similar, with a __Lavet-style stepping motor__ providing motion in both cases, the two clock types differ in drive voltage and their gearing. The former is typically driven with 24V impulses of alternating polarity, which jerk the minute hand forward, and almost imperceptibly, the hour hand. The modified quartz clock type uses 1.5V alternating impulses, which advance the second hand jerkily, and less apparently, the minute and hour hands. Because of cost considerations and lower voltage, the prototype of the WiFi Clock features a modified quartz clock. The modifications to the quartz movement consist of cutting the tracks on the integrated PCB in order to isolate the quartz clock electronics and to allow direct access to the coil of the motor.