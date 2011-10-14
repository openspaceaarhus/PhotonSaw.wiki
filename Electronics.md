Electronics and software stack:

## Client
This is the users own machine, running Inkscape or any other drawing program that talks to the lasers CUPS server over the network.
Alternatively any program can be used to generate postscript or pdf which can be uploaded via the web interface.

## Server
The server will be a small Linux machine sitting inside the laser cabinet itself, jobs are submitted via CUPS as print jobs, uploaded via the web interface or delivered via USB stick.

CUPS (generic printer interface for unixen) uses Ghostscript (turns vectors and rasters in postscript into gcode) which can then be stored, ready for lasering.

This should probably be an improved version of the converter from [LAOS](http://www.laoslaser.org/)

Improvements I want over LAOS: Remapping of greyscale to intensity in the server and queue management in the server.


## Real time MCU: gcode interpreter
Runs the gcode in real time, possibly grbl because it runs on an AVR and I quite like that, but it could also be the interpreter from [LAOS](http://www.laoslaser.org/).


## motor drivers
Probably Allegro A4988 based drivers, fed at 24V, perhaps delivered as Pololu [Pololu 1182](http://www.pololu.com/catalog/product/1182) modules, because that way I can try out the modules with Brix' drivers.


## Auxiliary MCU: Safety watchdog

The [[AuxMCU]] has its own page

