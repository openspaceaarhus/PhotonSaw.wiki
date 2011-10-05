The buildlog.net 2.x laser (aka. bln2) seems like a good source of inspiration, even though it's a bit on the small side:
http://www.buildlog.net/blog/2011/02/buildlog-net-2-x-laser/

The guy (bdring) who made the bln2 laser and runs buildlog.net has made a linear slide profile called MakerSlide and it looks awesome, I want it, bad.

The [MakerSlide store](http://store.makerslide.com/index.php?main_page=index&cPath=6) has just about all the special mechanical parts we need at fair prices, so unless the shipping costs are unreasonable, it looks like that's our main source of parts.

The only trick is that bdring [will not be taking orders until 22/10 at the earliest](http://www.buildlog.net/forum/viewtopic.php?f=30&t=804#p6037) so we have to figure out something to occupy us util then.

A solution to the lack of MakerSlide profile might be to go the old route of using steel-rails, the price of unhardened steel isn't too bad (144 DKK a meter) so that would do nicely and at 720 DKK in total including moms, it would probably be hard to beat the shipping on MS.

Specs:

* Width: 1800 mm: The chassis must be 1800 mm wide to accommodate the laser tube, but it can't be any wider or it will not fit in the CNC room.
* Depth: 800 mm: The door to the CNC room is 800 mm, so the machine cannot be any wider than this.

The chassis of the machine will be built out of either 30x30 or 20x20 mm MayTec aluminum profiles and it will look a lot like the bln2.

To further optimize the depth utilization and to protect the tube, it might be a good idea to stack the tube on top of the chassis, in a separate compartment, with an acrylic front, that will also give a safe place to put a current meter (behind the acrylic to ensure that a faulty shunt resistor doesn't expose the user to 35000 Volt).


## Airflow and compartments

To keep the laser and the electronics protected from fumes and fires I'd like to keep the cutting compartment separate from the electronics compartment and keep a higher pressure in the electronics and laser compartment than the room and the cutting compartment.

The air enters the electronics compartment via a filter and a 120mm fan, from there it flows into the laser compartment and out into the cutting compartment via the small hole the photons use, that should ensure that the small fan will always be able to keep a higher pressure, even when the exhaust fan is running.

To keep the machine clean (it sits in the dirty room), the fan will probably get a separate PSU with no off switch.


## Suppliers

### Maytec
So far the best supplier of aluminum profile seems to be:
http://www.maytec.de/ their danish representation is: http://www.tecnordic.dk/

The profile prices are online here:
http://www.maytec.org/_neue_daten/sites/download/preislisten/files/2009/PL-1-2009-E-Euro.pdf

### Igus
Igus has some cable chains that look like they might do the job:
http://www.igus.dk/wpck/default.aspx?pagename=overview_EasyChain

### Klee
Klee, has all sorts of nice looking V-groove bearings and guides, toothed belts and related hardware:
http://www.klee.dk/catalog/group/nodeid/hepcosimpl

### buildlog.net/cnc_laser

With the crazy high prices of legitimate linear bearings the kits page on buildlog.net is starting to look very attractive, using those parts would mean using a NMEA17 motor for the x-axis, but we have plenty of those, so that's ok: http://www.buildlog.net/cnc_laser/store/2x_kits_and_parts.php
