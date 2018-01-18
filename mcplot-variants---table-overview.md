**More columns if you scroll... ------>**

| Variant | Type |Zoom| Special cmdline switches | Special feature(s) | Output format(s) | Remark | Example output | 
| ------------- | ------------- | ------------- |------------- |------------- | -------------|-------------|-------------|
| mcplot-pyqtgraph | [Python 3](https://www.python.org) + [pyqtgraph](http://www.pyqtgraph.org) | Y | <pre>--invcanvas</pre> (invert colors) | Plot monitors "across" scan (Meta/ctrl+click). Choice of colormap (c). |  png(p) svg(s) | fast | |
| mcplot-matplotlib | [Python 3](https://www.python.org) + [matplotlib](http://www.matplotlib.org) | Y  | <pre>--html<pre> html/mpld3 output <pre>--format FMT</pre> save to FMT from cmdline <pre>--backend BCK</pre> use BCK backend for plot | Plot monitors "across" scan (Meta/ctrl+click). | ps(p) pdf(d) png(n) jpg(j) html, ...| slow | |
| mcplot-matlab | [BASH](https://www.gnu.org/software/bash/) + [Matlab](http://www.mathworks.com) or [iFit](http://ifit.mccode.org) or [Octave](https://www.gnu.org/software/octave/) | Y | None | None | Depends on plotter | Fallback solution | | 
| mcplot.pl (mcplot-pl on Windows) | [Perl 5](http://www.perl.org) + [PGPLOT](http://www.astro.caltech.edu/~tjp/pgplot/) | N | <pre>-pPLOTTER --format=PLOTTER</pre> can be used to forward output to PGPLOT, Gnuplot, Matlab, ... <pre>-i COMP</pre> only plot monitors with matching name <pre>-contour</pre> show 2D plots as contours in PGPLOT <pre>-ps/-psc/-gif</pre> save hardcopy| Legacy implementation | Depends on PGPLOT install, but ps(p)/psc(c) always available | Old | |
| ------------- | ------------- | ------------- |------------- |------------- | -------------|-------------|-------------|
| Plotters  | this | line |not |yet | available| in | release|
| ------------- | ------------- | ------------- |------------- |------------- | -------------|-------------|-------------|
| (mcplot-svg) | [Python 3](https://www.python.org) + SVG output | Y | None | None | Browser dependent | Web-oriented | |