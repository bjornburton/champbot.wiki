#Overview
This 20 A, 24 V dual H-Bridge is from Wingxing (Ebay) or Aliexpress store 325585.
It's nice for $35. It's SMT on what looks like FR4. Build looks OK. Some solder balls but not bad. Joints look good. Connectors are of a better construction than some. Heatsink mounting is poor as it result in board warpage which results in minimal contact with the MOSFETs. A backing plate would limit the warpage; I add one. Heatsink-compound should be added too. (For long term use, use a non-silicone compound).  

#Function
This uses a pair of LM393 dual comparators to control four ST L6384D and their MOSFETs. Those are nice drivers but it's important to consider that PWM must be less than 98% duty-cycle, since it uses a charge-pump that needs recovery.
There's an on-board regulator, an MC34063, which can power the circuit from the main supply. This is set if R3 (SET) is closed with a 0 &Omega; resistor (not included).
There is an analog current sensor output (CT).
PWM goes into IN1, direction goes into IN2.
The EN (Enable) input connects to the L6384D's pin 3 (DT/SD), a pin that both sets the dead-time and shuts it down. For this reason it should be considered open collector and not driven high. For this module, HiZ is Enabled. The safe bet is not to use it and let the module utilize it for dead-time only.
