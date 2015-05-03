Mapconv was created back in, well, probably 2000 or so. It is in C, and it mainly takes an [NMR](NMR) ("new map routine") file which specifies a [PIX](PIX) file, a BMP file, and a list of rectangles within the BMP to read from. Any script that calls it requires [256.bmp](256.bmp) in its local directory.

Mapconv has several flags as well.

* -r is the main one. It allows you to see which parts of the BMP do not have an entry in the PIX file. They will usually turn up grey.
* -t is the transparency color, if you want to overlap BMPs
* -s checks to see if the PIX files have entries in numerical order. It isn't critical if they don't, but it can help sort out errors.

The PIX files are under the control of Mapconv, and the way it manipulates PIX files will be discussed there.

Back [Home](Home).