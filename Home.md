This is a quick description of the PhotonSaw project and an index to the rest of the wiki.

The basic idea is to build a large 80W LASER cutter for OSAA and as a side-effect have some fun learning about mechanics, optics, stepper motors, cooling, svg, g-code, postscript and lots of other interesting techniques.

### User manual.

The host-based software is designed to be able to import different types of files, but the best and first format implemented is [[SVG]].

Different materials require different settings, so we try to keep a list of [[SuccessfulLaserSettings]] here.

### Rough plan of attack

These are the critical main parts of the project:

1. Buy the [[LaserSystem]], 80 Watt CO2 LASER and PSU and play around with it. -Done
1. Buy [[Optics]] - Done
1. Build [[Mechanics]] (X/Y/Z robot and enclosure)
1. Build [[Electronics]] (PSUs, Stepper drivers).
1. Code [[Software]] (g-code interpreter, postscript-to-gcode, access control, web server)
1. Install at OSAA (plumb into power, network and exhaust)


### Stretch goals

Once the critical goals have been reached there are several enhancements that could be done if we get too much funding:

1. Build a proper cutting table with a [honeycomb surface](http://www.easycomposites.co.uk/Category/Core-Materials/Aluminium-Honeycomb.aspx).
1. Build and program an embedded Linux box to offer a web interface for management and printer server.
1. Integrate gas fire suppression (CO2 tank + release valve)
1. Nitrogen generator for assist air and fire suppression.
1. Rotating jig for engraving or cutting round objects.

### Bookkeeping

* In parallel with the actual work we're also working on [[PayingForItAll]] though sponsorships.
* [[Sponsors]]
* [[ExpensesSoFar]]
