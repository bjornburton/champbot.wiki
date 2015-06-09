Geared motors are a necessity to match the low speed, high thrust we will be running, but geared or belted RC motors are expensive! The answer is three surplus B&D 12 V drills for main motors; one is a spare. These are way cheaper at only $13 each.

We now have a remote. One key aspect of a diving machine's RC is the ability to TX under water. High freq. units in the upper MHz and GHz can't penetrate water well so we have an old 27 MHz unit. They say 40 MHz will do too. This is a nice used digital unit only costing $20.

We are going to convert the two PWC signals (throttle and turn) to two PWM signals (port and starboard).

The $5 Trinket (ATtiny85) processor doesn't have the pins or resources to take 2 PWC, do math to resolve the radius, and generate 2 PWM with direction control outputs. So it has been replaced with a Pro Trinket (ATmega328p). I have half a plan for the code. Those signals will drive the H-Bridge. The H-Bridge will be modulate the 24 VDC to whatever we need to the motors (0 to +/-6 VDC).

I still need to encase the motors to create the water-tight drive units and mount them to the carrier assembly. 






