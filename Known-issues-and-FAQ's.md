# Platform issues
**WARNING: This page is a work in progress** (20181119)
## Windows
* ...
## macOS
* When using mcdoc from the command line e.g. <pre>mcdoc Source</pre> the generated links can not be followed. See https://github.com/McStasMcXtrace/McCode/issues/670 for a workaround
* On Mojave (10.14) and High Sierra (10.13) some users have reported compilation errors mentioning <pre>math.h not found</pre> See https://github.com/McStasMcXtrace/McCode/issues/676 how to resolve this
* If you are unable to run ´´´mcrun.pl --test´´´
## Linux
* On Debian 9 and newer, the default setup of the PGPLOT plotter uses the Giza libraries which e.g. does not produce png file successfully with mcdisplay.pl and mcplot.pl. See https://github.com/McStasMcXtrace/McCode/issues/558 for workarounds