OVERVIEW
======
**8-bit Hubble** is a desktop application that generates [PNG](https://es.wikipedia.org/wiki/Portable_Network_Graphics) images of galaxies
with an 8-bit appearance - also known as [Pixel Art](https://en.wikipedia.org/wiki/Pixel_art). 
The galaxies are random: number of stars, its color, size, position, shape, 
as well as other elements like background
color (technically, the [nebula](https://en.wikipedia.org/wiki/Nebula)) are randomly chosen.

**8-bit Hubble** its a humble tribute to:
- The [Hubble Space Telescope](http://hubblesite.org/), mankind's technological prodigy 
showing how important and amazing
the space exploration is. In fact, the images generated are somewhat similar 
to the ones at ["What is Hubble looking at now?"](http://spacetelescopelive.org/)
- Classic Videogames: technology made entertainment;
titles like R-Type DX, Super Mario World, Metroid,
and TMNT Turtles in Time serve as inspiration for the sprites of the application.
- [Bob Ross](https://en.wikipedia.org/wiki/Bob_Ross), the legendary painter. 
The "wet-on-wet" technique, used by Ross, serve as model to
the application algorithms (a kind of [Painter's Algorithm](https://en.wikipedia.org/wiki/Painter%27s_algorithm). 
A comparison between Ross famous catchphrases and the algorithm [can be seen here.](https://github.com/amcajal/8_bit_hubble/wiki/Page-6:-Bob-Ross-Algorithm)

The application is fully developed in the C programing language. Besides the "kernel" code, the two main libraries used by the application
are the GTK library -for the GUI version-, and the libPNG, that handles the creation of the PNG images.