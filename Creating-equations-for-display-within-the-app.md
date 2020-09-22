This is to document how to create the equations that display within the app.
# Software used
- LaTeX - I have used LyX to write the equations.
- EPS exporter - this comes with MacTeX, but you may need to check for your version of LaTeX.
- Affinity Designer - other vector programs may work, but I have not tried.

# Steps
1. Write your equation in LaTeX, and add the LaTeX code `\thispagestyle{empty}` to the top of the document to remove the page number.
2. Export the LaTeX file to an EPS - this is saved as a 72 dpi file.
3. Open the EPS file in Affinity Designer. Make sure to remove the background by going into Document Setup > Colour > tick Transparent background.
4. Export the EPS file as a PNG, by using the export wizard. You will need to apply a scaling factor to the measurements as follows:
    - 1x - 2.233
    - 2x - 4.466
    - 3x - 6.699