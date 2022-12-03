# Flight Preparation

## Startup

To activate the Ultralogger, you can flip the switch on the PCB, or keep that switch permanently on (towards the edge of the PCB) and instead install a switch on the wire for the battery. When ready to fly, the red indicator LED will be steady and on. There are two situations that will instead cause the LED to blink:

If the LED is blinking relatively slowly (every 500 milliseconds), the battery voltage is less than 3.84 volts, which correlates to about a 50% charge. Launching with a low battery may mean that part of your flight is not recorded, or landing is not detected. If the Ultralogger does not register a landing, the next time you go to download data it will dump the entire contents of the memory as a safety precaution. This may result in thousands of extra lines of blank data in your output. 

If the LED is blinking relatively quickly (every 100 milliseconds), there is still another flight stored onboard. Launching again will overwrite the old flight data.

## On the Pad

While on the pad, the Ultralogger will re-acquire its ground altitude reference every 30 seconds. If liftoff is detected within 10 seconds of a ground reference measurement, this measurement is discarded. This prevents the possible edge case of measuring ground altitude after liftoff, but before liftoff detection is activated. 

## Liftoff 

Once liftoff is detected, all LEDs are turned off and the Ultralogger will begin logging data at the set data rate. 

## Landing

If the Ultralogger has not changed in altitude by more than 1 meter over the course of 10 seconds, the Ultralogger assumes it has landed. This will cause the recording to stop, an end character to be written to the memory, and the LED to be set to constantly blink on and off once a second. This mode cannot be exited without power cycling the Ultralogger. 

# Rocket Integration

todo