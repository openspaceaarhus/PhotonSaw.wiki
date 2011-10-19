I'm considering making a custom board with the G-code interpreter and the stepper drivers in a form factor that makes it easy to fit a CPU cooling profile, because I trust that much more than small FET-heatsinks glued to the tops of ICs.

The board will need connections for:

* 24V power in.
* Gantry 9 pins: Gnd, 4 pins for X+Y limit switches, 4 pins for X motor.
* Z-lift 11 pins: Gnd, 2 pins for Z limit switches, 8 pins for Y + X motors.
* Laser PSU 5 pins: Gnd, Fire (out), PWM (out), +5v sense (in), Interlock (in).
* FTDI-layout serial port header.
* ISP 6 pin header.
* Debug and monitoring header: Gnd, step X+Y+Z, 6x Endstops, Fire, Interlock, Reset

This board would house the stepper drivers as well as the gcode interpreter, it would be enough to run the entire machine, but without any extra monitoring.

The board will be based on ATmega324, even though the ATmega324 would be adequate, because:

* It's cheaper than the '328 and it's in stock locally.
* It has a bigger brother with the same footprint and 4 KB RAM.

## Real time MCU: gcode interpreter
Runs the gcode in real time, possibly grbl because it runs on an AVR and I quite like that, but it could also be the interpreter from [LAOS](http://www.laoslaser.org/).


## motor drivers
Probably Allegro A4988 based drivers, fed at 24V, perhaps delivered as Pololu [Pololu 1182](http://www.pololu.com/catalog/product/1182) modules, because that way I can try out the modules with Brix' drivers.

The driver could also be a custom board with [TIs drv8811](http://www.ti.com/product/drv8811) which does 2.5 A per coil and is much easier to solder.
