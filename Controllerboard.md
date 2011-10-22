Controlling the machine can be done by one of several existing systems, in particular [Smoothie project](http://smoothieware.org/) has a very nice design and it runs on a 32bit ARM so it's easy to extend.

The best hardware for running Smoothie seems to be [the LPC1769 LPCXpresso board](http://www.embeddedartists.com/products/lpcxpresso/lpc1769_xpr.php) which is a board that comes with a jtag interface that can be separated out and all the pins of the LPC1769 broken out in a prototyping friendly 0.1" footprint.

The tools for the LPC1769 seem to be very nice as well (gcc, what more could you need).

My first plan was to stick 32 KB of serial RAM on an ATmega328 which could just make it, but it's going to be tight and not very expansion friendly, besides, I want to get some experience with ARM32, so now the grand scheme is to build a mother board that takes the LPCXpresso board, V2, if it ever comes will get the LPC1769 mounted directly on the board.

LPC1769 and its gcode interpreter will be responsible for all control of the machine but an ATmega328 will sit on the board and keep an eye on the main controller, any fault will result in the watchdog turning off the laser and the motor drivers and signaling the main controller via an alarm pin and providing details via UART.

The board will need connections for:

* 24V power in.
* X,Y,Z,A axis, each with a 4 pin motor and two 2 pin limit connectors.
* Laser PSU 5 pins: Gnd, Fire (out), PWM (out), +5v sense (in), Interlock (in).
* USB
* General-purpose inputs for: E-stop, Lid switches, flow sensor
* NTC inputs for temperature measurement and flow sensing (ADC with pullup)
* RC Servo outputs (gnd, 5V, pwm): Lid lock, Aiming laser. 
* 24V PWM outputs: Fans and water pump.
* 24V / 500 mA outputs for powering external relays: Exchaust, Assist air.

This board will house the stepper drivers as well as the gcode interpreter and the watchdog.


### Real time MCU: gcode interpreter
Runs the gcode in real time it could also be the interpreter from [LAOS](http://www.laoslaser.org/), but I'm partial to [Smoothie project](http://smoothieware.org/)


### Motor drivers
The driver IC is [TIs drv8811](http://www.ti.com/product/drv8811) which does 2.5 A per coil and is much easier to solder than the Allegro chips, I've ordered 8.


### Engraving enhancement

Engraving will be done by implementing a new g-code which will take an array of pixels and two X-coordinates to spread those pixels over without moving the Y-axis.

To be able to engrave we need to store at least one bit for every pixel in a line of he raster, the 32 bit ARM has 64 KB of RAM which should be plenty for the raster buffer.


### Stuff I forgot to buy at Mouser
* [0.25 Ohm / 1 Watt current sense resistors, need 16](http://dk.mouser.com/ProductDetail/IRC/LRC-LR2512-01-R250-F/?qs=sGAEpiMZZMtlleCFQhR%2fzQdI2eXWcTquLUG0S9SRxjs%3d)


