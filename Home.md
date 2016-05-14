# Welcome to the SaveAsOcr wiki!

[[https://github.com/ioudas/SaveAsOcr/blob/master/wiki/img/mainscreen.png|alt=mainscreen]]

**Input directory:** Directory with input files (images, pdfs)

**Output directory:** Output files will be written to this directory

**Match regex:** Regex pattern with capture groups using parentheses ()

**Replace regex:** Name of resulting file name. Use $X where X is ordinal of capture group from "Match regex" field. 

***

## Example:

**Input file name:** file.pdf

**File contents**: 
> > > Name: Azimuth

> > > Place of Birth: Earth

**Match regex**: Name:(.*)\nPlace of Birth:(.*)

**Replace regex**: $1-$2

**Resulting file name:** Azimuth-Earth.pdf