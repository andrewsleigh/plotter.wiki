The plotter expects a stream of GCode commands to control the motors. There are many ways you can chain together software to get to this stage. Working backwards from the plotter.

Motor control

The plotter itself is controlled by an Arduino running [[Grbl firmware|Firmware]]

GCode streaming

I use CNCJS running on a Raspberry Pi, although you can a