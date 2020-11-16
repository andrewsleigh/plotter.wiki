It’s difficult to give a comprehensive BOM because there is so much flexibility in the design, and so many choices depend on what you have to had. Nevertheless, here is an attempt at a reasonable baseline.

## Motion Control

* Arduino Uno (I’d recommend a genuine Arduino to reduce the risk of EM interference which can play havoc with your servo motor)
* Motor Control Shield
* 2 x Stepper Drivers (A4988-style, but I’d recommend Trinamic drivers for quieter operation)
* 2 x Nema 17 Stepper motors (‘17’ refers to the physical size, you will need to specify the power as well. I used these 7 oz ones from Ooznest, which are fine: https://ooznest.co.uk/product/nema17-stepper-motors/

I’m this configuration the motor control shield is mounted on the Arduino, and the stepper drivers mounted on the shield. You can also get versions that mount a smaller Arduino Nano on to the shield, alongside the drivers, which would make for a more compact design that does the same thing. You would need to adapt the Arduino housing to fit this config.



## X Axis

Length of 2060 V-Slot aluminium extrusion. 

I used a 75 cm length, but anything from 40 cm up is good. Make sure you use V slot and not one of the other profiles of extrusion.

An earlier version used two lengths of 2020 extrusion with a 20 mm gap in between. It doesn’t matter, just use what you have. A single piece of 2060 is stiffer, which means less drooping of the pen end and so more reliable plotting, but you could easily make other designs stiffer.

You will need to tap M5 holes in the ends of the extrusion. 

2GT Timing belt (buy a length about 2.5 x the length of your extrusion.
E.g. https://ooznest.co.uk/product/2gt-gates-open-timing-belt-per-metre/

30-tooth 2GT pulley (for 6 mm belt, 5 mm bore) e.g. https://ooznest.co.uk/product/2gt-pulleys/
This pulley has a large enough diameter to run the belt on either side of the extrusion. If you want to run the belt in a gap inside some extrusion (or you’re using the 2020 design) you’ll need a smaller diameter pulley. You could print one.

Idler pulley (of roughly the same diameter as your main pulley) e.g. https://ooznest.co.uk/product/2gt-smooth-idler/
You could also print one.

3D printed parts:

* End bracket for idler pulley
* End bracket for motor
* Shield for motor end (purely cosmetic)
* Box and lid for Arduino

Hardware

Low profile M5 bolts to attach brackets to V-Slot
Drop-in Tee Nuts for V-Slot e.g. https://ooznest.co.uk/product/drop-in-tee-nuts/


## Gantry


## Y Axis



## Pen Lifter

* SG90 Servo motor (e.g. https://thepihut.com/products/towerpro-servo-motor-sg90-hv-continuous-rotation)
* 3 wire jumper extension 
* 2 x smooth 5 mm diameter rods (I used rods from an old kite, any smooth, consisten diameter rods will do, but you will need to adapt the 3D files to fit)
