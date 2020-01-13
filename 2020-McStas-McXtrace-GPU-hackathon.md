# Practical information:
* Takes place January 27th-31st 2020 at DTU in Kongens Lyngby, Denmark
* Location: Building 310 module 062, DTU. See below map for further details.

![Map of DTU Lyngby Campus](http://www.mcstas.org/map-lyngby-campus.png)

# Computing infrastructure:
We have access to several GPU-infrastructures:
* GPU-queues at the [DTU HPC infrastructure](https://www.hpc.dtu.dk/?page_id=2129) (V100 cards and more). Interactive logins via 1) ssh login2.hpc.dtu.dk 2) voltash or sxm2sh. Further guidance available [https://www.hpc.dtu.dk/?page_id=2759](here.)
* Local fysik.dtu.dk resource "hypatia" (8 x GeForce GTX 1080s)
* a Local DELL laptop (Quadro T2000)

# Current porting status etc.:
* Consult http://new-nightly.mccode.org/ for daily tests etc.
* Main project board at https://github.com/McStasMcXtrace/McCode/projects/11

# Recipe for setting up dev env at login2:
```
git clone https://github.com/McStasMcXtrace/McCode.git
ln -s ~pkwi/pgi/ pgi
ln -s ~pkwi/nsight-systems/ nsight-systems
mkdir McStas
mkdir McStas/mcstas
ln -s ~pkwi/McStas/mcstas/miniconda3/ McStas/mcstas/miniconda3 
```
Next, add these lines to your .bashrc
```
export PATH=$HOME/McStas/mcstas/miniconda3/bin:$PATH
module load mpi/3.0.0-gcc-6.4.0
export PATH=$HOME/pgi/linux86-64/19.4/bin/:$PATH
export PATH=$HOME/nsight-systems/bin:$PATH
```
(log out and log back in or source .bashrc for the remaining setup.)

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