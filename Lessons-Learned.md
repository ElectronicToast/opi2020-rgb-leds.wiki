## What Went Well

### 1. Modularity

The six music reactive center column RGB LED strips (6 x 60 LEDs, 1 n each) was controlled by one Bifröst RGB LED controller and powered by one computer power supply. I packaged these, with all the necessary wiring, into a cardboard box that I called "Valhalla" (despite the Doctor Who theme, I used names from Norse mythology to pay homage to Marvel OPI, 209, where music reactive RGB LEDs made their debut at Ruddock). What I had the night before OPI was a box that had, sticking out of it
* 6 3-wire bundles with connectors (JST SM) ready to plug into individual LED strips, each about a meter long.
* A USB cable, for serial connection to the Arduino Nano on Bifröst.
* An aux 3.5mm stereo cable, for the line level music input to Bifröst.
* A power cable for the PSU.
The box was tested with the 6 strips on the ground that night, at 4:30 in the morning. The next day, we simply attached the strips into place on the center console, and I plugged in my box, and things worked.

Of course, most electronics on OPI (and interhouse parties at Caltech in general) are done in a very ad-hoc fashion: breadboarding or deadbug soldering directly on the production setup is the norm. However, for electronics systems like RGB LED setups, which are substantially more complex than e.g. the LEDs and switches on the center console, a modular approach brings considerable benefit. I did not have to touch the internals of Valhalla all day leading up to and during OPI. Additionally, having a self-contained box that can just be plugged in on the day of OPI (and easily removed after, and reused for other purposes) is nice.

## 2. Budgeting Time for Testing

I had the experience of working on OPI up until the minute the party started with the first music reactive RGB LED setup at Ruddock in my time (2016-2020), Marvel OPI in 2019. With complex electronic-software systems like individually addressable RGB LEDs, this is ill advised. 

I fortunately did not repeat this in 2020.

My advice for any Rudd who wishes to build something like the center column RGB LEDs:
- Finalize hardware by the night before. That means hardware working and tested, but not necessarily mounted on the party.
- Finalize software by the night before. Have all software that will end up on the hardware during the party prepared, version controlled, whatever.
- Finish mounting the hardware on the party by dinnertime on the day of OPI.

## What Did Not Go Well

### 1. Parties and Wi-Fi don't interact well

One of the innovations that was to happen at OPI 2020 was the use of a Raspberry Pi to flash (upload code to) the Arduino Nanos on the Bifröst RGB LED controllers. This was done through SSH and a simple Bash script that invokes the AVRDUDE command to flash a `.hex` (binary) file to the ATmega328p MCU over a serial connection. The Pi was connected to the Nanos with USB cables. The workflow went something like this:

1. Generate a `.hex` file of your code with the Arduino IDE (or avr-gcc, or whatever...)
2. Put it in the `/center-column/bin` folder and push
3. SSH into the Pi and pull
4. Run one of the flash scripts with your filename as an argument

A personal router was set up in Ruddock near the courtyard, and the Pi was connected to that via a monitor and keyboard-mouse before going headless. It was great. Log in, `cd` into the directory, punch `./flash.sh blue-fire-mviz.hex`, and boom, music reactive blue fire in the time that AVRDUDE took to flash (~6-8 seconds).

However,
- The Pi, along with the Bifrösts, were positioned underneath the center console of the TARDIS - a mass of wiring and metal.
- Humans absorb 2.4 GHz really well.

As a consequence, the connection between the Pi and the router was trash - it was on the network, but we couldn't SSH. I ended up having to jump into the pit in the middle of OPI, under the center console, to reprogram with a physical connection to my laptop. 

The built-in WLAN transceiver on the Pi won't cut it in any future OPI. Get something better. Or landline.

### 2. No redundant programming methods

Bifröst was designed with a HC-05 Bluetooth transceiver reprogramming socket and interface hardware, which I designed with inspiration from [this](https://sites.google.com/site/wayneholder/inexpensively-program-your-arduino-via-bluetooth). I used it during development, but it never found its way onto either of the two production Bifrösts.