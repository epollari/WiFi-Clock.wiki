# WiFi Clock

## Summary

Many public venues — train stations, airports, hospitals and schools, to name just a few — are equipped with wall clocks. It goes without saying that it's very important that the clocks all display the correct time and the same time. To this end, these so-called _slave clocks_ are wired to a single _master clock_ that sends electrical impulses to the slave clocks. These impulses drive an electro-mechanical movement inside the slave clock that advances the hands. The same impulses can also be used to drive a digital slave clock. The WiFi Clock aims to do the same, but without the dedicated wiring, and if so desired, without the master clock. Thanks to Wi-Fi, which is ubiquitous these days, the WiFi Clocks keep themselves perfectly synchronised, deriving their supreme accuracy from GPS and/or highly-accurate time servers on the Internet.

## Technical description

### The hardware

The WiFi Clock has the _LinkIt Smart 7688 Duo_ development board at its core. The LinkIt Smart 7688 Duo combines the _MT7688AN_ SoC (MPU) with an auxiliary microcontroller, the _ATmega32U4_ (MCU). The MPU supports the _OpenWrt_ Linux distribution, while the MCU runs sketches developed with the popular _Arduino_ IDE. The MPU and MCU communicate with one another over a UART connection.

The WiFi Clock also incorporates a slave clock, either a traditional, purpose-built slave clock or a modified quartz wall clock. Although the two clock types share many traits — for starters, both rely on a _Lavet-style stepping motor_ for motion — they differ in things like voltage and gearing. The former clock type is typically actuated with 24V impulses of alternating polarity that make the minute hand jerk forward. A second hand is usually missing. In contrast, the modified quartz clock type uses 1.5V alternating impulses derived from an AA battery. The impulses advance its second hand jerkily, while the minute hand barely moves. Due to lower cost and a more manageable drive voltage, the prototype of the WiFi Clock described here features a modified quartz clock. The modifications to the quartz movement involve filing through the tracks on the integrated PCB in order to cut off the quartz clock electronics, and soldering wires to the electromagnetic coil of the stepping motor. The AA battery can go as it serves no purpose any longer.

![Source: UTS](http://www.u-t-s.de/images/Quartz/19_Rundschaft_FB.jpg)

The newly-soldered wires are connected to two ATmega32U4 I/O pins. A resistor, connected in series with the motor coil, completes this ostensibly simplistic drive circuit. The two I/O pins take turns in briefly sourcing and sinking 3.3V, subjecting the coil to voltages of alternating polarity. These short impulses briefly energise the coil, with current flowing first in one direction and then in the other, coaxing the rotor of the motor to flip 180 degrees, each time in the same direction. Each rotor flip translates into a one-second step of the second hand. The in-series resistor brings the voltages down to (-/+) 1.5V, the design voltage of the motor. The circuit appears simplistic in the sense that a coil is an inductive load that normally requires diodes to snub flyback. However, these diodes can be safely omitted thanks to the dampening effect of the resistor and the low impedance of the ATmega32U4. The duration of impulses varies from one quartz movement to another, but the movement used in the prototype exhibited 37-millisecond impulses prior to modification. It goes without saying that the smart thing to do is to leave that unchanged in the WiFi Clock.

![Source: GlobalSat](http://2.bp.blogspot.com/_TEh9S_3h60A/S2CndzjYDLI/AAAAAAAAABM/8U-fbsqMP5w/s400/GlobalSat-BU-353-WaterProof-USB-GPS-Receiver.gif)

For an accurate time source, the choice fell on GPS. GPS satellites, thanks to their onboard atomic clocks, broadcast a superbly accurate representation of _universal time_ (UTC) along with the navigational signals that allow GPS receivers to compute their location, speed and heading. Due to economies of scale, GPS receivers have seen a dramatic drop in price, with suitable units costing $10 or so at their cheapest. The type, often referred to as a _GPS mouse_, sends so-called _NMEA-183_ sentences to a USB port. The UTC time (and date) is easily parsed from the NMEA sentences.

### No ordinary clock

It's important to note that the internet is chock-a-block with DIY GPS clock projects, many of which are based on the Arduino. It's equally important to stress that the WiFi Clock is nonetheless in a league of its own: it constitutes a precise timing _network_ rather than a precise stand-alone clock. Still, so as not to reinvent the wheel, the WiFi Clock puts readily available and time-tested (no pun intended) Arduino libraries to good use. These libraries parse GPS data and perform time zone corrections, including jumping back and forth every year on account of daylight saving. Daylight saving is a chore to implement because of dissimilar rules worldwide.

While it's technically feasible to add a GPS receiver to each WiFi Clock, it's not advisable. Cost aside, a GPS receiver requires an unobstructed skyview, which may sometimes be difficult to arrange indoors. This is were Wi-Fi comes to the rescue. The master clock — the only WiFi Clock to be fitted with a GPS receiver -- shares its GPS data with all slave clocks — not over USB, but over Wi-Fi. The carefully timed NMEA sentences also trigger the slave clocks to advance their hands, keeping them in perfect sync with the master. While Wi-Fi transmission and data processing impose delays, these are so miniscule that the end-users — that's us humans — won't catch on.

Initial reception and dissemination of the GPS data is handled by the MPU inside the master clock. A very helpful software package exists for this purpose. _Gpsd_ is a daemon that receives data from the GPS receiver and provides the data to multiple applications. These applications or clients can run on the same LinkIt Smart 7688 Duo alongside the gpsd daemon, or on other networked LinkIt Smart 7688 Duos without the daemon — those are respectively the master clock and the slave clocks. The gpsd package also comes with test clients, one of which — _gpspipe_, it's called — can be made to pipe data from gpsd back into a serial port — just what the doctor ordered. The serial port here is the one that interconnects the MPU and the ATmega32U4 MCU. In other words, the MCU receives GPS data as if it was coming from a GPS receiver directly.

This magic is achieved with the following commands:

`gpsd -b -G -n /dev/ttyUSB0`

`gpspipe -r -s /dev/ttyS0` 

The first command launches the gpsd daemon and makes it read from _/dev/ttyUSB0_, which receives data from the GPS receiver. Gpspipe reads the data from gpsd, through localhost port 2947, and pipes it to serial device _/dev/ttyS0_, which connects to the MCU. If run on a networked LinkIt Smart 7688 Duo, there's no need for another gpsd daemon instance, so the gpspipe command is somewhat different:

`gpspipe -r -s /dev/ttyS0 master.local`

Here _master.local_ denotes the zeroconf hostname of the master WiFi clock.

It was a bit of a speed bump that the gpsd binaries are no longer maintained for _Chaos Calmer_, the OpenWrt release in the LinkIt Smart 7688 firmware. Gpsd being open source, source code availability isn't the problem, but building gpsd for the LinkIt Smart 7688 isn't trivial. Bespoke OpenWrt make and configuration files are needed. Fortunately, these are on [openwrt.org](http://openwrt.org), although extensive googling was in order to locate them. Another hurdle was setting up the OpenWrt SDK. The downloadable Linux archive on MediaTek Labs wouldn't work, but the one on openwrt.org fortunately did. Configuring gpsd startup options on OpenWrt is troublesome, too, on account of the sparse documentation. Careful study of the relevant files showed that setting the option _listen_globally_ finally stopped gpsd from rejecting external connection attempts, a definite no-no for WiFi Clock. The gpsd binaries that are missing from [openwrt.org](http://openwrt.org) are included in this repository.

### Over to Arduino

In receiving NMEA sentences via gpsd, the MCU keeps a lookout for one particular sentence. It starts with the identifier _$GPRMC_, followed by a string of comma-delimited fields that include the time and date. Actually, the _tinygps_ library presents these on a silver platter. Remember that we’re dealing with UTC time and date, so there’s some calculating to do before we have local time. This chore, too, we can delegate to an Arduino library: _timezone_. What rolls out is local time (we lost interest in the date — that was for the benefit of timezone). But we’re not finished yet. Local time, expressed in digits, is all good and well for digital clocks. We’re dealing with an analog clock here.

It’s no great revelation that the hands on an analog clock don't move independently of one another — they’re moved by an intricate gear train. If the second hand moves, so do they other two hands, be it very slowly. From a computational point of view, it’s therefore safe to pretend that minutes and hours don’t exist and that time is be expressed in seconds only. Of course, the normal 0 to 59 range won’t do any longer, but 0 to 43,199 will. Why 43,199? Because the number of seconds accrued since midnight — or since noon — never exceeds that figure. 

So to humour our computer, we have to convert 24-hour, _hh:mm:ss_ time into an unwieldy number of 12-hour seconds. If the hours are greater than twelve, we subtract twelve from them. If they equal twelve, we zero them. The “hourly” result is then multiplied by 3,600 (because there are that many seconds in an hour). Next, the minutes are multiplied by 60 and that result is added to the previous result. All that remains is adding the seconds as-is to the previous result and we have our seconds since midnight (or noon).