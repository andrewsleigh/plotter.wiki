The plotter expects a stream of GCode commands to control the motors. There are many ways you can chain together software to get to this stage. Working backwards from the plotter.

## Motor control

The plotter itself is controlled by an Arduino running [[Grbl firmware|Firmware]]

## GCode streaming

I use [[CNCJS running on a Raspberry Pi|CNCJS]], although you can also run this from a desktop computer if you don’t mind your computer being tied up running the process and being physically attached to the plotter with a USB cable.

## Creating GCode from vector art

After too much time wasted with Inkscape plug-ins I have switched to [[Lightburn|Lightburn]] to create GCode. I find it works well with PDF files.

## Creating vector art

There are many options! I like
* Processing, with the PDF export plugin
* Blender, with the freestyle addon 
* Illustrator or Inkscape

