Notes for turning a dumb 9V door chime into a smart doorbell.

# Lubuntu 18.04 LTS Development Environment

Chosen as a reasonably lightweight OS to run on an old 32-bit Intel Core Duo laptop.  Get up-to-date as follows:

    $ sudo apt update
    $ sudo apt full-upgrade

At time of writing, this gave Lubuntu 18.04.5.

## LTSpice under Wine

### Add the WineHQ Ubuntu repository.

Get and install the repository key, then add the repo.

    $ wget -nc https://dl.winehq.org/wine-builds/winehq.key
    $ sudo apt-key add winehq.key
    $ sudo apt-add-repository 'deb https://dl.winehq.org/wine-builds/ubuntu/ bionic main'
    $ sudo apt update

Install Wine

    $ sudo apt install --install-recommends winehq-stable

It wasn't necessary to separately download other packages.

### Install LTSpice

1. Download `LTSpiceXVII.exe` for Windows 7, 8 and 10, from [Analogue Devices](https://www.analog.com/en/design-center/design-tools-and-calculators/ltspice-simulator.html)
2. Execute `LTSpiceXVII.exe` using the Wine Program Runner.
3. LTSpice should install, creating menu items and a desktop icon, and downloading several required packages automatically (`wine-mono` and `wine-gecko`).
4. Add any extra components necessary from [LTWiki](http://ltwiki.org/index.php?title=Components_Library_and_Circuits)


## Programming ESP32 board with Lubuntu 18.04 LTS i386.

1. Install Arduino IDE as per [the instructions](https://www.arduino.cc/en/Guide/Linux), choosing 32-bit download.
2. Install `pip` if not already present: `sudo apt install python-pip`
3. Install Python serial library: `sudo pip install pyserial`.
4. Add user to `dialout` group to allow access to USB port:

    $ sudo usermod -a -G dialout <username>

4. Open Arduino IDE, and add Espressif Systems repo to the list of additional Board Manager URLs in Preferences:

    https://dl.espressif.com/dl/package_esp32_index.json

5. In Board Manager, install the ESP32 board, and select the right model (Wemos D1 Mini ESP32, in this case).

## References

* [ESP32 tutorials](https://randomnerdtutorials.com/projects-esp32/)
* [Getting started with the D1 mini](https://gist.github.com/carljdp/e6a3f5a11edea63c2c14312b534f4e53)
* [ESP8266 smart doorbell implementation](http://there.oughta.be/a/smart-doorbell)
* [Reducing ESP8266 power consumption](https://diyi0t.com/how-to-reduce-the-esp8266-power-consumption/)
* [Beginners Guide to Wiring Things to the GPIO](https://www.raspberrypi.org/forums/viewtopic.php?f=44&t=216304)
* [GPIO pin electrical specs](http://www.mosaic-industries.com/embedded-systems/microcontroller-projects/raspberry-pi/gpio-pin-electrical-specifications)
* [Arduino with Optocouplers](http://www.martyncurrey.com/arduino-with-optocouplers/)
* [4N32 optocoupler data sheet](https://media.digikey.com/pdf/Data%20Sheets/Vishay%20Semiconductors/4N32_4N33_Rev_Mar_2017.pdf)
* [1N5817 diode data sheet](https://www.vishay.com/docs/88525/1n5817.pdf)