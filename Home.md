Welcome to the color_blobs_3 wiki!

A grid of selectable size 5x5 - 40x40 is randomly patterned with colored squares. Then the colors coalesce into similarly colored groups - driven to attractors for that color.

This started as an analysis of how to partition citizens into election districts, but it has similarity with other problems of grouping and sorting. This is probably the 3rd or 4th iteration. And it is cleaner than all the others.

Written in Javascript, running in a plain index.html web page, with the ability to download and upload saved states of the grid.

The delay is milliseconds per update cycle. 

The circles are proportional in area to the number of colored tiles of that color. They disperse so that they don't overlap, to the extent possible.

The grid size goes up to 40x40, and the calculations go up as N^3, so there are practical limits.

About 1 random cell moves per cycle, and only 1 space in any of 8 directions, as puts it closer to the target color center.

Colors: B/W - 2 colors, 1 bit; 3 colors RGB; 4 colors RGB+Black, 8 colors Black,R,G,B,RG,RB,GB,RGB-White; 27 - 0, 128 255 for each of R,G,B giving 3^3 = 27 colors

Files are saved as JSON representations of internal state, to the downloads directory, and uploaded from there.
![image](https://github.com/nradonic/color_blobs_3/blob/master/screen_shot.jpg)