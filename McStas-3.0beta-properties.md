1. New code-generation scheme based on functions instead of #defines, which brings
    * Much improved compilation-times, the code is better suited for modern compilers
    * The neutron ```_particle``` is now represented by a struct
    * The component types and instances are also represented by structs
    * In the generic ```TRACE``` function of a given component type, the ```_comp``` var is short-hand for "whatever the component instance is"
    * New instrument section of ```USERVARS %{ double example_flag; %}``` which enriches the ```_particle``` struct
    * In component ```DECLARE``` blocks, assignments ** can no longer be done **. Variables in this scope are automatically so-called "```OUTPUT PARAMETERS```" (we may deprecate that keyword completely for the "real" McStas 3.0 release
    * Components no longer support ```DEFINITION PARAMETERS```, instead the ```SETTING PARAMETERS``` must be used, which now includes a ```vector``` and ```string``` type supplementing the (default) ```double/MCNUM``` and ```int``` types.
    * New macros have been added for 
        * ```INSTRUMENT_GETPAR```
        * ```MC_GETPAR3```
        * FIXME: document these fully
    * Further, the new cogen implements support for point 2 below.
    * Status on CPU (20200220) is that [134 out of 176 instruments](http://new-nightly.mccode.org/2020-02-20/stats.txt) from the mcstas-3.0 branch compile for CPU - and most run as expected.
2. Limited support for OpenACC acceleration on NVIDIA GPU's
    * ```#pragma``` driven, inserted by the code-generation, but also implemented in (many, not all) libs and comps
    * Status on GPU (20200220) is that [91 out of 176 instruments](http://new-nightly.mccode.org/2020-02-20/stats.txt) from the mcstas-3.0 branch compile for GPU. These 91 instruments include in total 73 out of 213 components. Out of the functional instruments, around 45 produce meaningful data at this point.
    * Speedups measured using top-notch [NVIDIA V100 datacenter cards](https://www.nvidia.com/en-us/data-center/v100/) are in the range of 10-600 with respect to a single-core CPU, see below figure which was generated for an "ideally" parallel instrument. Consult e.g. the [graphical output page for the February 20th test run](http://new-nightly.mccode.org/2020-02-20/2020-02-20_output.html).

![](http://tmp.mcstas.org/V100-speedups.png)