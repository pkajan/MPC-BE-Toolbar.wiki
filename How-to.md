Download and install (or use portable editions):

**Inkscape **> https://inkscape.org/en/release/ ( https://media.inkscape.org/dl/resources/file/inkscape-0.92.3-x64.7z )
**ImageMagick **> https://www.imagemagick.org/script/download.php ( https://www.imagemagick.org/download/binaries/ImageMagick-7.0.8-6-portable-Q16-x64.zip )

Edit **convert.cmd** at line 3 to 7:
SET inkscape=YOUR_PATH_TO_INKSCAPE
SET ImageMagick=YOUR_PATH_TO_IMAGEMAGICK
SET svg_in=YOUR_PATH_TO_SVG
SET png_out=YOUR_PATH_TO_PNG
SET png_DPI=DPI

Save & RUN