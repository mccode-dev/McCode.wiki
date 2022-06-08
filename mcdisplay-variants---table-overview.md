All of the below tools are listed by their McStas name, think "mxdisplay" in the case of McXtrace

**Default trace visualiser "mcdisplay" indicated in bold below**

**More columns if you scroll... ------>**

| Variant | Type |2D/3D| Special cmdline switches | ToF mode | Output format(s) | Remark | Example output | 
| ------------- | ------------- | ------------- |------------- |------------- | -------------|-------------|-------------|
| **mcdisplay**-pyqtgraph | [Python 3](https://www.python.org) + [pyqtgraph](http://www.pyqtgraph.org) | 2D x 3 planes | <pre>--invcanvas</pre> (invert colors) | <pre>--tof</pre><pre>--TOF</pre><pre>--ToF</pre> |  png(p) svg(s) | max <pre>-n1e3</pre> | |
| mcdisplay-matlab | bash + [matlab](https://www.mathworks.com) or recent versions of [octave](https://www.gnu.org/software/octave/) | 3D  | | | backend dependent | Currently does not show the events | |
| mcdisplay-webgl | [Python 3](https://www.python.org) + [WebGL](https://en.wikipedia.org/wiki/WebGL) | Full 3D | <pre>--nobrowse<pre> to avoid spawning broswser | No | html/ WebGL/ Javascript then print| max <pre>-n1e3</pre> | |
| mcdisplay-mantid | [Python 3](https://www.python.org) + [Mantid](http://www.mantidproject.org) | 3D | None | None | XML |Generates IDF file for inclusion in NeXus output | | 
| mcdisplay.pl (mcplot-pl on Windows) | [Perl 5](http://www.perl.org) + [PGPLOT](http://www.astro.caltech.edu/~tjp/pgplot/) | 2D x 3 with PGPLOT, 3D with Matlab | <pre>-pPLOTTER --format=PLOTTER</pre> can be used to forward output to PGPLOT, Gnuplot, Matlab, ...  <pre>-ps/-psc/-gif</pre> save hardcopy <pre>--complete</pre> When outputting XML, also describe component geometry <pre>--tmax=VAL</pre> ToF axis limit when in --TOF mode| <pre>--TOF/-T</pre> | Depends on PGPLOT install, but ps(p)/psc(c) always available | Old | |
| Plotters  | below | this |not |yet | available| in | release|