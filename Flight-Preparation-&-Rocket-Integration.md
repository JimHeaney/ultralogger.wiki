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

If the Ultralogger has not changed in altitude by more than 1 meter over the course of 10 seconds, the Ultralogger assumes it has landed. This will cause the recording to stop, an end character to be written to the memory, and the LED to be set to blink on and off once a second indefinitely. This mode cannot be exited without power cycling the Ultralogger. 

# Rocket Integration

The Ultralogger must be mounted vertically during flight, with the USB port facing towards the fins and the switch facing towards the nosecone. If mounted upside-down, the accelerometer would read off a constant 2g, since it is not compensating for Earth's gravity properly. If mounted horizontally, no usable acceleration data will be recorded. 

To record altitude, the Ultralogger needs access to the surrounding air. In most rocket designs, this is achieved by placing small vent holes in the body of the avionics bay. If you are using any other pressure-based altimeters (such as those found in most deployment computers), the holes already made for those are sufficient. If you need to cut/drill holes, it is best to do it as far from the edges of the tube as possible, and do not position any pressure-based devices directly underneath the hole. For better/more stable measurements, multiple small holes should be drilled, rather than one large one. The rule of thumb is to have at minimum a 0.03" hole for every 20 cubic inches of volume. If drilling 3 or 4 holes, just divide that hole size by 2. So for a 3-inch rocket with a 4-inch payload bay, you'd have (1.5^2 * pi * 4) 29 cubic inches, which would require approximately a 0.04" hole or 4 0.02" holes. For smaller rockets that'll require very small holes like this, it is usually easiest to make a pin hole in the side of your rocket then just use a piece of wire or a small file to widen it slightly. If the hole is bigger than calculated it will be fine. 

Due to its very small size, there are no mounting holes on the Ultralogger. Instead, it is recommended to mount it to an avionics sled or similar in your avionics bay using zip ties, velcro straps, or similar. Simply cut two holes, above and below, where you intend to mount the Ultralogger, and then feed through the zip tie or velcro. Then, pull the Ultralogger tight against the sled. It is recommended to secure it above and below, rather than side-to-side, since it may slip out under launch forces. Securing the Ultralogger in both directions will make for an even more reliable attachment. 

In smaller rockets that do not have an avionics bay, it is possible to directly integrate the Ultralogger inside the parachute bay. This method is not recommended since it can lead to hot ejection gasses hitting the Ultralogger, degrading its accuracy over time. If you do go this route to installing the Ultralogger, it is important that you put as much material and space between it and the deployment charge for your parachutes. Use plenty of wadding and place the Ultralogger on the far side of the bay from your charges, on the other side of the parachute and shock cord. To secure the Ultralogger in this flight configuration, a loop of 100lb Kevlar shock cord can be attached to the small hole at the top of the PCB, near the switch. This loop should then be secured to one of the rigid mounting points for the recovery harness, such as an anchoring loop in the nosecone or an eye bolt. It may be worth wrapping the Ultralogger in some sort of foam to protect it if it will be inside the parachute bay. Make sure to use an open-cell foam and don't wrap it too tight, so that the altimeter can still breathe.