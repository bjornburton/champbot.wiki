#Overview
This 20 A, 24 V dual H-Bridge is from Wingxing (Ebay) or Aliexpress store 325585.
It's nice for $25. It's SMT on what looks like FR4. Build looks OK. Some solder balls but not bad. Joints look good. Connectors are of a better construction than some.
Heatsink mounting is poor as it result in board warpage which results in minimal contact with the MOSFETs. A backing plate would limit the warpage. There was no heat-sink compound.

#Function
This uses a pair of LM393 dual comparators to control four ST L6384D and their MOSFETs. Those are nice drivers but it's important to consider that PWM must be less than 98% duty-cycle, since it uses a charge-pump that needs recovery.
There's an on-board regulator, an MC34063, which can power the circuit from the main supply. This is set if R3 (SET) is closed with a 0 &Omega; resistor (not included).
There is an analog current sensor output (CT).

The EN (Enable) input connects to the L6384D's pin 3 (DT/SD), a pin that both sets the dead-time and shuts it down. For this reason it should be considered open collector and not driven high. For this module, HiZ is Enabled. There is a warning in the chips datasheet about noise susceptibility and lead length so the safe bet is not to use it and let the module have it for it's dead-time.

##PWM goes into IN1, direction goes into IN2?
I wish! This thing is an odd-ball and the datasheet is really awful. One part of the datasheet seemed to indicate that PWM is on IN1. Page two indicates that this is incorrect by giving an example titled "Simplest use" which seems to be right. Hold IN2 low and it's in forward. Hold IN1 low and it's in reverse. PWM goes to whichever pin is not low. This makes it a bit of a challenge to use with a microcontroller. To do a straight connections means two timer comparators for one motor, wasting a timer. Or hacky PWM outside of proper timers. With a couple resistors (each channel) off of the PWM I could use two OC outputs to force whichever pin low on the H-Bridge, wasting two outputs. An old fashioned quad NOR (7402) may be in order. With inverted inputs the logic will keep the PWM on one pin and direction on the other. As far as work it's about the same and resistors and additional outputs.     

#Enhancements
I've added a backing-plate of 16 ga steel with a perf-board insulating layer. This was fitted with longer M3X12 screws. Heatsink-compound was use be added too to cover surface imperfections. For long term use, a non-silicone compound should be used, or maybe a sil-pad, but I only had the cheap stuff handy.  
