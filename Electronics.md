Electronics and software stack:

## Client
This is the users own machine, running Inkscape or any other drawing program that talks to the lasers CUPS server over the network.
Alternatively any program can be used to generate postscript or pdf which can be uploaded via the web interface.

## Server
The server will be a small Linux machine sitting inside the laser cabinet itself, jobs are submitted via CUPS as print jobs, uploaded via the web interface or delivered via USB stick.

CUPS (generic printer interface for unixen) uses Ghostscript (turns vectors and rasters in postscript into gcode) which can then be stored, ready for lasering.

This should probably be an improved version of the converter from [LAOS](http://www.laoslaser.org/)

Improvements I want over LAOS: Remapping of greyscale to intensity in the server and queue management in the server.


## gcode interpreter
Runs the gcode in real time, possibly grbl because it runs on an AVR and I quite like that, but it could also be the interpreter from [LAOS](http://www.laoslaser.org/).


## motor drivers
Allegro A4988 based drivers, probably fed at 24V, perhaps delivered as Pololu [Pololu 1182](http://www.pololu.com/catalog/product/1182) modules, because that way I can try out the modules with Brix' drivers.


## Auxiliary MCU: Safety watchdog

The machine will need an interlock tied into the lid and e-stop, but some things are harder to detect via a simple switch, those are the things the watchdog monitors:

* Stepper clock to yank interlock if all steppers stop and the laser is firing (g-code crash)
* If the laser is on and we hit an end stop then the g-code has malfunctioned.
* Cooling water flow, stop if it's too low.
* Cooling water temperature, stop if too high.
* Exhaust air flow, stop if too low.
* Assist air pressure, stop if too low.

In addition the watchdog will also monitor the E-stop and the lid switches to be able to tell the user why we're stopping.

As an extra shutdown measure the watchdog will also control a mirror that can be moved into the beam to deflect the beam into a large metal plate, in case the PSU fails on, the same mirror will also engage the red aiming laser.
