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


## Generating files with IMD and IDL.
Using a version of the script/program found in support/scripts - layer_SiO2.pro we may generate a mirror reflectivity file by means of the following recipe (on Linux), assuming you have access to IDL and IMD.
1. Start IDL: `idl`
2. From witin the IDL command prompt, compile but don't actually run imd by `.compile imd`. You can also do `.r imd` but then you have quit the GUI first.
3. Generate a set of layer depths: `zdepths=[100,200,300]`
4. Specify a set of materials: `mats=['Cr','Zr','Ir']`
5. Set q limits ans steps: `qq=[0.001,200,1.001]`
6. Run the scripting layer: `qcompute_gen, 'output_data', mats, zdepths, qq,'I am a comment to appear in the header'`

This will generate an output file with the specified name which contains the relevant reflectivities. Replace the qq-array with two energy, glancing angle triplets if you prefer to have reflectivity on an absolute scale including absorption. 