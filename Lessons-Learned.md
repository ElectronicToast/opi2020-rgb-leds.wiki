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