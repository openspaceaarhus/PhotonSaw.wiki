This is a quick description of the PhotonSaw project and an index to the rest of the wiki.

Rough timeline:

1. Buy 80 Watt CO2 LASER and PSU and play around with it (ETA: 2/10).
1. Buy [[Optics]]
1. Build [[Mechanics]]
1. Build [[Electronics]].


Electronics and software stack:

1. CLient: Inkscape or any other drawing program that talks to CUPS or postscript.
1. Server: CUPS (generic printer interface for unixen) uses Ghostscript (turns vectors and rasters in postscript into gcode) which can then be stored, ready for lasering.
1. gcode interpreter: Runs the gcode in real time, possibly grbl.
1. motor drivers: Allegro A4988 based drivers, probably fed at 24V
