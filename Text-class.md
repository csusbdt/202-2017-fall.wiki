Problem: Develop a means to render text in video from a bitmap font.  Your code should be object-oriented and used to extend the program you wrote for the [[Image loading]] problem.

<!--
See this [command line article](http://www.instructables.com/id/Add-text-to-images-with-Linux-convert-command/)
for possible help with the assignment or directly access the [documentation on convert](https://www.lifewire.com/convert-linux-command-unix-command-4097060).
-->

On Mac, you can generate bitmap fonts using [bmGlyph](https://www.bmglyph.com/).  On Windows, you can use [AngelCode's Bitmap Font Generator](http://www.angelcode.com/products/bmfont/).  You are free to use other methods of obtaining a bitmap font to experiment with.

Your program needs to read in the image data for the bitmap font and the metadata that describes the location of glyphs in the image and their properties (width, kerning).

