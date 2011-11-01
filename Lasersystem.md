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


###Chiller###

Keeping the water temperature down to 30 deg is going to be very hard using only radiators and fans, so we might need to build a phase-change chiller, which uses a freezer compressor to keep the reservoir temperature down to 25 deg C.

A cheap and easy way to get a chiller would be to repurpose [a cheap air conditioner](http://www.harald-nyborg.dk/merinfo.asp?varenr=5020&n=10) [possibly a used one](http://www.dba.dk/air-condition-season-air/id-78577329/) so it cools water in stead of air, most of the machine could be left as is, as it would only need to be set to keep the water down to 25 degC. 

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


###Measurements on actual cooling system###

The new pump only provides 3.5 liter/minute flow, but we have some very long 7mm ID tubes so we might be able to get some more flow by using larger tubes for most of the system.

At 3.5 liter / minute we go from 25 to 30 degrees water temperature in about 4 minutes of 100% load, it takes about the same time to cool down again, so we think we have about half the cooling capacity we need.

Measuring the input and output temperature along with the flow rate shows that the tube outputs around 275-300 Watt of heat when running at full power.

##Progress##

* [First demo run](https://plus.google.com/105359218037313894224/posts)
* [Toasting bread](http://www.youtube.com/watch?v=4JzRfQKhZZQ&feature=related)
* [Testing on meat](https://plus.google.com/105359218037313894224/posts/A9yYniAoEpX)
* [General tomfoolery](https://plus.google.com/105359218037313894224/posts/RutLifWahmz)
* [First cut using a lens](http://www.youtube.com/watch?v=6MxIIjfiBsg&feature=youtu.be)
* [Bigger pump for closed cooling](https://plus.google.com/105359218037313894224/posts/WFgYBEUwebb)
* [Improved cooling](https://plus.google.com/105359218037313894224/posts/2ESnjjPbmof)
* [Measured power loss in tube](https://plus.google.com/105359218037313894224/posts/NCWGDNeBQf1)