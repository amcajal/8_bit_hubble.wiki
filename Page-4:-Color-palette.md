COLOR PALETTE
======
Once again, the 8-bit term makes reference to the look of the images, not to a [8-bit palette](https://en.wikipedia.org/wiki/8-bit_color).

To obtain such 8-bit look, a reduce color palette is used. The palette contains only 216 entries, and its based in the [ANSI escape code](https://en.wikipedia.org/wiki/ANSI_escape_code).
In fact, an almost perfect mapping can be done between the application color palette and the hexadecimal values of such ANSI colors. Another
source of "inspiration" to choose the colors, is the [256 colors of the Xterm terminal](https://commons.wikimedia.org/wiki/File:Xterm_256color_chart.svg).

![xterm_color_extract](https://github.com/amcajal/8_bit_hubble/blob/master/project/doc/media/xterm_color_extract.png)

However, these are not the only colors used in the images. Through the generation of shades and tints 
(two shades and two tints for each color),
the total number of available colors is much higher (more than 1000). 
This keeps that 8-bit looking, but provides a "cooler" sensation, giving the sprites
shadows and depth.

![8bh_tint_shades](https://github.com/amcajal/8_bit_hubble/blob/master/project/doc/media/8bh_tint_shades_example.png)

The color palette itself is codified as a vector of 32-bit data type elements, each one holding one RGB color.