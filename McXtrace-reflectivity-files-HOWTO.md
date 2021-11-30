This page is intended to document how reflectivity datafiles for use with McXtrace may be generated.

McXtrace includes a few data-files (in the data folder of your installation), that may be used as examples, but other than that these are simply ascii-files that contain either material parameters from which one may compute reflectivity number or reflectivity itself. McXtrace accepts a few different parametrizations of reflectivity, e.g. as function of q, or as a function of Energy and glancing angle &theta.

## Reflectivity as a function of q
In this case the header of the file should contain the following lines.
<code>
 #param=q
 #q_min=0.1
 #q_max=0.2
 #q_step=0.01
 0.1 1.0
 0.101 0.99
 ...
</code>

