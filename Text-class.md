Problem: Develop a means to render text in video from a bitmap font.  Your code should be object-oriented and used to extend the program you wrote for the [[Image loading]] problem.

<!--
See this [command line article](http://www.instructables.com/id/Add-text-to-images-with-Linux-convert-command/)
for possible help with the assignment or directly access the [documentation on convert](https://www.lifewire.com/convert-linux-command-unix-command-4097060).
-->

On Mac, you can generate bitmap fonts using [bmGlyph](https://www.bmglyph.com/).  On Windows, you can use [AngelCode's Bitmap Font Generator](http://www.angelcode.com/products/bmfont/).  You can use these programs to create a bitmap font or you can use another method of obtaining a bitmap font.  

A bitmap font should come in 2 files: an image file showing all the glyphs (characters) in the font and a metadata file containing the location of the glyphs in the image and kerning adjustments for specific character pairs.

Your program needs to read in the image data and the metadata and use this information to render text in a video that you generate.
