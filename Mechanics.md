The buildlog.net 2.x laser seems like a good source of inspiration, even though it's a bit on the small side:
http://www.buildlog.net/blog/2011/02/buildlog-net-2-x-laser/

Some of the parts might even be relevant for our machine:
http://www.buildlog.net/cnc_laser/store/2x_kits_and_parts.php


## Linear bearing alternatives

The most expensive mechanical bit is the linear bearings, but there are two alternatives:

#### Rollon compact rails

These look interesting: http://www.rollco.dk/p11.asp

Like all other machine parts in .dk they will probably be outrageously expensive, but I'm looking into getting a price.

The long axis will get a T rail opposite a U rail, the short axis will get only one T rail:

* TLC28-720  (720 mm TLC28)
* TLC28-1200 (1200 mm TLC28)
* ULC28-1200 (1200 mm ULC28)
* CSW28-80-2Z-T (3 bearing T-slider)
* CSW28-80-2Z-T (3 bearing T-slider)
* CSW28-80-2Z-U (3 bearing U-slider)


#### V-rail + V-groove bearings

The V-rail is available from Klee at 1500 + moms + shipping, they only have crazyexpensive bearings (318 kr/each we need 9), but buildlog.net has cheap bearings and mounting plates at 410 kr and a second package containing v-rails for 700.

The buildlog.net parts don't quite fit the larger size of PS, but I bet it would be possible to get a custom order with longer rails.

I'm jealous of the US for having McMaster-Carr...

V-Rails: http://www.klee.dk/catalog/product/vnr/055013000

##### less V-rail + V-groove bearings + plain bearings

A way to save some V-rails would be to drop the rails for one side of the double axis and simply use a couple of plain bearings riding on the opposite alu profile, that would drop the cost of rails to a more manageable 1026 kr and remove any alignment problems between the two long axis rails.


#### Igus DryLin W rails with hybrid rails

Igus makes some very neat looking rails with some very simple bearings and they are very nice, compact, and relatively cheap, total cost including both rails and bearings for X/Y: 1700,- kr

Rail WS-10-80: http://www.igus.dk/WPCK/default.aspx?pagenr=2003&CL=DK-da
Bearing WJRM-01-10: http://www.igus.dk/wpck/default.aspx?Pagename=N09_5_12_WJRM&CL=US-en
Rail data: http://www.igus.dk/iProsvc/Download.aspx?File=P02600500GBen.pdf&Name=DryLin_WQ10.pdf
Bearing data: http://www.igus.dk/iProsvc/Download.aspx?File=P02601700USen.pdf&Name=Drylin_WJRM.pdf

The only problem with this system is that I'm a bit nervous about the tolerances of the hybrid bearings as they are not really made for this use.

Perhaps we could make some nylon or POM wheels for riding on 10mm rails and create our own bearing system to get the best of both worlds (compact, light, nice rails and high accuracy).

#### Igus Drylin W rails with PCB wagons and standard ball-bearings

Use the same rails as above, but build the wagons out of (CNC cut) PCB material 1.5 mm copper clad, that holds 90 degree ball bearings such as these:

http://www.ebay.com/itm/NMB-5mm-X-11mm-X-4-MM-Stainless-Steel-Ball-Bearings-18-/150665061791?pt=Radio_Control_Parts_Accessories&hash=item231456659f

The wagons need 2x2 bearings on top and an adjustable part with 2x2 bearings on the bottom.

PCB fibre glass is both very stiff and very light and it's easy to solder together at 90 angles, with proper design it should be possible to cut it out accurately on the small table saw with the diamond blade and get a very strong part. 

When we get the metal-CNC (PCB mill) up and running we can cut these parts out of 4mm alu and get even more legit parts, best of all it all packs flat for shipping if we want to sell kits.

The price would be around 70% of the pure igus solution and I'm pretty sure it will have lower weight and friction, higher stiffness and accuracy.

## Suppliers

### Maytec
So far the best supplier of aluminum profile seems to be:
http://www.maytec.de/ their danish representation is: http://www.tecnordic.dk/

The profile prices are online here:
http://www.maytec.org/_neue_daten/sites/download/preislisten/files/2009/PL-1-2009-E-Euro.pdf

### Igus
Igus has some cable chains that look like they might do the job:
http://www.igus.dk/wpck/default.aspx?pagename=overview_EasyChain

Igus also has some nice looking linear bearings, (w-doule rail + WJRM hybrid bearings) which might be a good alternative:
http://www.igus.dk/wpck/default.aspx?pagenr=3596&C=US&L=en

### Klee
Klee, has all sorts of nice looking V-groove bearings and guides, toothed belts and related hardware:
http://www.klee.dk/catalog/group/nodeid/hepcosimpl

Specifically the V-rails look like we could use them and they are not very expensive:
http://www.klee.dk/catalog/product/vnr/055011000

For some reason Klees V-groove bearings are around 10 times as expensive as comparable bearings from the buildlog.net 2.x kit store, so we will certainly not be buying any of those.

### buildlog.net/cnc_laser

With the crazy high prices of legitimate linear bearings the kits page on buildlog.net is starting to look very attractive, using those parts would mean using a NMEA17 motor for the x-axis, but we have plenty of those, so that's ok: http://www.buildlog.net/cnc_laser/store/2x_kits_and_parts.php

