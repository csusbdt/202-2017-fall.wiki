Problem: Develop a means to render text in video from a bitmap font.  Your code should be object-oriented and used to extend the program you wrote for the [[Image loading]] problem.

On Mac, you can generate bitmap fonts using [bmGlyph](https://www.bmglyph.com/).  On Windows, you can use [AngelCode's Bitmap Font Generator](http://www.angelcode.com/products/bmfont/).  You can use these programs to create a bitmap font or you can use another method of obtaining a bitmap font.

* [File format documentation for Anglecode font files](http://www.angelcode.com/products/bmfont/doc/file_format.html)
* [Table of ASCII codes](http://www.asciichars.com/_site_media/ascii/ascii-chars-landscape.pdf)

A bitmap font should come in 2 files: an image file showing all the glyphs (characters) in the font and a metadata file containing the location of the glyphs in the image and kerning adjustments for specific character pairs.

Your program needs to read in the image data and the metadata and use this information to render text in a video that you generate.

__Requirements:__

* resulting program generates a video that includes text 
* uses a [proportional font](https://en.wikipedia.org/wiki/Typeface#Proportion) and not a monospaced font
* applies [kerning](https://en.wikipedia.org/wiki/Kerning) to adjust character positions
* code should follow an object-oriented design; makes use of various classes to implement functionality (Image, Font, Glyph, etc.)
