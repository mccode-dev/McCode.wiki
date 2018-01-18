**Default "mcrun" executor indicated in bold below**

| Variant | Type | cmdline switches |Environment vars|
| ------------- | ------------- | ------------- |------------- |
| **mcrun** | [Python 3](https://www.python.org) |  <pre>-c, --force-compile</pre> force rebuilding of instrument <pre>-p FILE, --param=FILE</pre> read instr parameters from file FILE <pre>-N NP, --numpoints=NP</pre> set number of scan points <pre>-L, --list</pre> use a fixed list of points for linear scanning <pre>-M, --multi</pre> run a multi-dimensional scan <pre>--autoplot</pre> open plotter on generated dataset <pre>--embed</pre> store copy of instrument file in output directory (enabled by default) <pre>--mpi=NB_CPU</pre> spread simulation over NB_CPU>0 machines using MPI (use auto as value to let mpirun decide for itself)<pre>--machines=machines</pre>defines path of MPI machinefile to use in parallel mode <pre>--optimise-file=FILE</pre> store scan results in FILE (defaults to: "mccode.dat") <pre>--no-cflags</pre> disable optimising compiler flags for faster compilation <pre>--verbose</pre> enable verbose output <pre>--write-user-config<pre> generate a user config file| <pre>MCSTAS_OVERRIDE</pre> - specify McStas lib location <pre>MCSTAS_CC_OVERRIDE</pre> - specify the C compiler <pre>MCSTAS_CFLAGS_OVERRIDE</pre> - specify the CFLAGS to use during compilation <pre>MCSTAS_MPICC_OVERRIDE</pre> - specify the mpi-enabled C compiler to use in --mpi mode . |
| mcrun.pl/mcrun-pl | [Perl 5](https://www.perl.org) |  <pre>-c, --force-compile</pre> force rebuilding of instrument <pre>-p FILE, --param=FILE</pre> read instr parameters from file FILE <pre>-N NP, --numpoints=NP</pre> set number of scan points <pre>--optim=COMP</pre> Add COMP to the list of monitors to maximize (optimization criteria, requires Math::Amoeba) <pre>--optim-prec=PREC</pre> Relative requested accuracy of criteria (1e-3) <pre>--optim-file=FILE</pre> Defines filename for storing optim results. (Defaults to "mcoptim_XXXX.dat")<pre>--mpi(=NB_CPU)</pre> spread simulation over NB_CPU machines using MPI (use auto as value to let mpirun decide for itself)<pre>--machines=machines</pre>defines path of MPI machinefile to use in parallel mode <pre>--optimise-file=FILE</pre> store scan results in FILE (defaults to: "mccode.dat") <pre>--no-cflags</pre>Does not use CFLAGS for faster compilation <pre>--test(=INSTR)</pre> Execute McStas selftest and generate report (for all/one/several instruments)| <pre>MCSTAS</pre> - specify McStas lib location <pre>MCSTAS_CC</pre> - specify the C compiler <pre>MCSTAS_CFLAGS</pre> - specify the CFLAGS to use during compilation <pre>MCSTAS_FORMAT</pre> - specify the output format to use (McStas/NeXus). <pre>var_OVERRIDE</pre> versions of the above are also honoured. |
| Executors below this | not yet in | release|

**Instrument options - generic to all instruments, added to an mcrun cmdline:**
<pre>
  Instr options:
   -s SEED   --seed=SEED      Set random seed (must be != 0)
   -n COUNT  --ncount=COUNT   Set number of neutrons to simulate.
   -d DIR    --dir=DIR        Put all data files in directory DIR.
   -f FILE   --file=FILE      Put all data in a single file.
   -t        --trace          Enable trace of neutron through instrument.
   -g        --gravitation    Enable gravitation for all trajectories.
   -a        --data-only      Do not put any headers in the data files.
   --no-output-files          Do not write any data files.
   -h        --help           Show help message.
   -i        --info           Detailed instrument information.
   --format=FORMAT            Output data files using format FORMAT.
                              (format list obtained from <instr>.out -h)
</pre>