# Practical information:
* Takes place January 27th-31st 2020 at DTU in Kongens Lyngby, Denmark
* Location: Building 310 module 062, DTU. See below map for further details.

![Map of DTU Lyngby Campus](http://www.mcstas.org/map-lyngby-campus.png)

# [[GPUhack infrastructure]]

# [[GPUhack dev-ops]]

# Current porting status etc.:
* Consult http://new-nightly.mccode.org/ for daily tests etc.
* Main project board at https://github.com/McStasMcXtrace/McCode/projects/11

Build a McStas 3.0-dev from your local checkout
```
cd McCode
./build_loc_3.0_tree 
```
(Will check out mcstas-3.0 branch automatically)

To run your newly built McStas, execute
```
$HOME/McStas/mcstas/3.0-dev/environment

The new shell started here is now set up for running this version of mcstas:

McStas version 3.0-dev (Jan. 13, 2020)
Copyright (C) DTU Physics and Risoe National Laboratory, 1997-2020
Additions (C) Institut Laue Langevin, 2003-2020
All rights reserved

To end using this version of mcstas, exit this shell.

mpi/3.0.0-gcc-6.4.0 is already loaded.
```