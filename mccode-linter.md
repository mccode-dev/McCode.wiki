We recommend to use the `cppcheck` c-linter to help you spot potential problems with your component / instrument code.

The McStas/McXtrace tools are preconfigured to run `cppcheck`, but it is not added as a dependency - so you will have to manually install it on your system. (We recommend using a conda-based enviroment where both McStas/McXtrace and cppcheck is installed.)

* `mcrun/mxrun` provides the `-C` / `--c-lint` switch that will generate code for a given instrument and run the linter
* `mctest/mxtest` provides the `--lint` switch that will run the linter in a [[mctest]] run

**Please** do not think that you know a given warning from `cpplint` is “not relevant”! Your code will not be merged to the McStas/McXtrace repo until all warnings and remarks are resolved!