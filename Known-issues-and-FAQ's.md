# Platform issues
**WARNING: This page is a work in progress** (20181128)
## Windows
* If you are behind a proxy server, chances are that you are unable to download the Python and/or Perl dependencies. The solution is to set the below variable in a McStas terminal shell and
<pre>HTTP_PROXY=http://your_proxy_ip:port</pre> and
  * Python: run the conda and pip commands listed in https://github.com/McStasMcXtrace/McCode/blob/master/meta-pkgs/windows/python-install.bat.in
  * Perl: run the ppm commands listed in https://github.com/McStasMcXtrace/McCode/blob/master/meta-pkgs/windows/postsetup.bat
## macOS
* When using mcdoc from the command line e.g. <pre>mcdoc Source</pre> the generated links can not be followed. See https://github.com/McStasMcXtrace/McCode/issues/670 for a workaround
* On Mojave (10.14) and High Sierra (10.13) some users have reported compilation errors mentioning <pre>math.h not found</pre> See https://github.com/McStasMcXtrace/McCode/issues/676 how to resolve this
* If you are unable to run <pre>mcrun.pl --test</pre> on your mac, chances are you did not install our Perl dependencies. Please use the script https://github.com/McStasMcXtrace/McCode/blob/master/support/MacOSX/Check-dependencies/Check-PL-dependencies.command (also came with your downloaded package)
## Linux
* On Debian 9 and newer, the default setup of the PGPLOT plotter uses the Giza libraries which e.g. does not produce png file successfully with mcdisplay.pl and mcplot.pl. See https://github.com/McStasMcXtrace/McCode/issues/558 for workarounds