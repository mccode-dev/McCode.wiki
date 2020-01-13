# Practical information:
* Takes place January 27th-31st 2020 at DTU in Kongens Lyngby, Denmark
* Location: Building 310 module 062, DTU. See [https://www.dtu.dk/english/-/media/DTU-endk/About-DTU/CAMPUSES/LYNGBY-campus/map-lyngby-campus.ashx](the official DTU map) for further details.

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
git clone https://github.com/McStasMcXtrace/McCode.git```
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