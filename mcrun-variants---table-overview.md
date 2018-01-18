**Default "mcrun" executor indicated in bold below**

| Variant | Type | cmdline switches | Special feature(s) | 
| ------------- | ------------- | ------------- |------------- |
| **mcrun** | [Python 3](https://www.python.org) |  <pre>Options:
  --version             show program's version number and exit
  -h, --help            show this help message and exit

  mcrun options:
    -c, --force-compile
                        force rebuilding of instrument
    -p FILE, --param=FILE
                        read parameters from file FILE
    -N NP, --numpoints=NP
                        set number of scan points
    -L, --list          use a fixed list of points for linear scanning
    -M, --multi         run a multi-dimensional scan
    --autoplot          open plotter on generated dataset
    --embed             store copy of instrument file in output directory
    --mpi=NB_CPU        spread simulation over NB_CPU machines using MPI
    --machines=machines
                        defines path of MPI machinefile to use in parallel
                        mode
    --optimise-file=FILE
                        store scan results in FILE (defaults to: "mccode.dat")
    --no-cflags         disable optimising compiler flags for faster
                        compilation
    --verbose           enable verbose output
    --write-user-config
                        generate a user config file

  Instrument options:
    -s SEED, --seed=SEED
                        set random seed (must be: SEED != 0)
    -n COUNT, --ncount=COUNT
                        set number of neutrons to simulate
    -t, --trace         enable trace of neutron through instrument
    -g, --gravitation, --gravity
                        enable gravitation for all trajectories
    -d DIR, --dir=DIR   put all data files in directory DIR
    --format=FORMAT     output data files using format FORMAT (format list
                        obtained from <instr>.out -h)
    --no-output-files   Do not write any data files
    -i, --info          Detailed instrument information
</pre> (invert colors) | | 
| mcrun.pl/mcrun-pl | [Perl 5](https://www.perl.org) |  <pre>--invcanvas</pre> (invert colors) |  | 
| Executors | below | this not yet |  in  release|