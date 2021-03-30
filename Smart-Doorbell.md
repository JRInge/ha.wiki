Notes for turning a dumb 9V door chime into a smart doorbell.

* [Getting started with the D1 mini](https://gist.github.com/carljdp/e6a3f5a11edea63c2c14312b534f4e53)
* [Reducing ESP8266 power consumption](https://diyi0t.com/how-to-reduce-the-esp8266-power-consumption/)
* [Beginners Guide to Wiring Things to the GPIO](https://www.raspberrypi.org/forums/viewtopic.php?f=44&t=216304)
* [GPIO pin electrical specs](http://www.mosaic-industries.com/embedded-systems/microcontroller-projects/raspberry-pi/gpio-pin-electrical-specifications)
* [Arduino with Optocouplers](http://www.martyncurrey.com/arduino-with-optocouplers/)


How should I interface a solenoid to a RPi GPIO input?

I want to use a Raspberry Pi 4 to turn my existing dumb doorbell into a smart one.  The doorbell is a simple chime, consisting of an electromagnet in series with a push switch and a 9V battery. When you push the button, the magnet pulls the ringer across to hit one chime; when you release it, a spring pulls it back to hit another.  To tell if the doorbell has been pushed, I think need to use GPIO to detect whether the electromagnet solenoid has been energised.  However, I need to avoid the GPIO being burnt out by either the 9V battery, or the spike of reverse voltage caused when the solenoid de-energises.

**What is the best way to safely interface the solenoid circuit to the GPIO?**

To be clear, I don't want to control the solenoid, just to detect whether it has been activated. I also realise that an RPi 4 is probably overkill for the task, but I already have one running other tasks conveniently close by to the doorbell. My current best idea is shown below:

The idea is that the optocoupler (PC817 or 4N25?) with R1 and R2 (330Ω and 3.3kΩ) would give me a nice logic input, while limiting the current to the GPIO if it was misconfigured as an output.  The diode (probably 1N4001) would take care of the reverse voltage spike from the solenoid, and R3 (1kΩ) would limit the current from the battery to 0.9mA, to avoid burning out the optocoupler LED.

I did think about using a simple potential divider instead of the optocoupler (as per [this answer](https://raspberrypi.stackexchange.com/questions/117253/how-can-i-use-a-gpio-input-pin-for-a-12v-circuit)), but decided that with the solenoid involved, it would be too tricky to get the output at the right level to reliably trigger HIGH on the GPIO, without taking it over 3.3V.  When the solenoid is energised, the load pulls down the battery voltage considerably; I thought that a divider on its own would be too sensitive to changes in the battery characteristics over time.  I also discounted rewiring the doorbell so that the switch interfaced directly to one GPIO pin, then using another GPIO to control the solenoid through a relay. My wife will kill me if the doorbell doesn't still work normally if I foul up something on the software side, or decide to use the RPi for something else!

Does the optocoupler circuit look like it will work (without destroying the GPIO)?  Are there any potential pitfalls I have missed?  Is there a more sensible approach to detecting the doorbell press?