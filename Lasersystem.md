##The laser tube itself##

The tube is 1600 mm long.
Ground connector and water outlet is at the output end.

##HV PSU##

Pinout:

1. Enable - Active low - Internal Pull down
1. Enable - Active low - Internal pull up
1. Enable - Active low - Internal pull up
1. GND
1. Modulation (0 V = min, +5 V = max)
1. +5 V out

All the enable inputs have to be active (low) for the laser to fire.

If left unconnected input 1 will be active, 2 and 3 will be inactive.


##Cooling##

The laser tube will need water cooling, so for testing and later use I've added some nice silicone tubing and some fittings that allow us to use the pumps and radiators donated by Rune.

###Cooling calculation###

Constants:

* Waste heat (P): 800 Watt (aka 800 Joule / second)
* Temperature drop over radiator (T): 10 K
* Water flow (m): 4 kg / minute (67 g/s)
* Specific heat of water (C): 4.185 J/(g*T)

Power can easily be calculated as a function of water flow and temperature difference:
P = m*T*C

Let's say we measure 3 degrees of temperature drop over the radiator, at the minimum 4 liter / minute
P = (4000/60) g/s * 3 K * 4.185 J/(g*T) = 837 Watt

As the power transferred from water to air by the radiator is a function of the temperature difference between the water and the air, higher water flow will increase the power transfer in addition to lowering the temperature gradient over the tube.
