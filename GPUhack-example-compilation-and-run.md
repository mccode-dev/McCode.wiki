# Compile an instrument for GPU execution
```
hpclogin2(username) $ cp $MCSTAS/examples/BNL_H8.instr
hpclogin2(username) $ mcstas BNL_H8.instr
Warning: 'V_sample' is an obsolete component (not maintained).
CFLAGS=
hpclogin2(username) $ pgcc -ta=tesla:cc70,managed,deepcopy -Minfo=accel -DUSE_PGI -DNOSIGNALS -DRNG_ALG=2 BNL_H8.c -o BNL_H8.out
```

Meaning of the various switches:
* -ta=tesla - make the target architecture "tesla" i.e. graphic card. multicore also available for CPU use
* cc70: "Compute capability 7.0" - needs not be set explicitly
* managed: Make memory "CUDA managed memory" - we should try to eliminate this requirement
* deepcopy: Attempt to copy structures with content - not currently sure this has any effect
* -Minfo=accel: Give extra information on acceleration achieved
* -DUSE_PGI: Use the special McStas defines to enable support for PGI compiler / GPU
* -DNOSIGNAL: Suppress use of "signals", believe this is indeed implicit if USE_PGI
* -DRNG_ALG=2: Use the new KISS rng

Output is (currently - 20200113)
```
PGC-W-0221-Redefinition of symbol MC_RAND_MAX (BNL_H8.c: 495)
PGC-W-0118-Function Table_File_List_store does not contain a return statement (BNL_H8.c: 5986)
noprintf:
   1143, Generating acc routine seq
         Generating Tesla code
str_comp:
   1148, Generating acc routine seq
         Generating Tesla code
str_len:
   1158, Generating acc routine seq
         Generating Tesla code
mcget_ncount:
   3299, Generating acc routine seq
         Generating Tesla code
mcget_run_num:
   3306, Generating acc routine seq
         Generating Tesla code
coords_set:
   3536, Generating acc routine seq
         Generating Tesla code
coords_get:
   3548, Generating acc routine seq
         Generating Tesla code
coords_add:
   3558, Generating acc routine seq
         Generating Tesla code
coords_sub:
   3571, Generating acc routine seq
         Generating Tesla code
coords_neg:
   3584, Generating acc routine seq
         Generating Tesla code
coords_scale:
   3595, Generating acc routine seq
         Generating Tesla code
coords_sp:
   3606, Generating acc routine seq
         Generating Tesla code
coords_xp:
   3615, Generating acc routine seq
         Generating Tesla code
coords_len:
   3626, Generating acc routine seq
         Generating Tesla code
coords_mirror:
   3632, Generating acc routine seq
         Generating Tesla code
coords_print:
   3650, Generating acc routine seq
         Generating Tesla code
rot_set_rotation:
   3698, Generating acc routine seq
         Generating Tesla code
rot_test_identity:
   3734, Generating acc routine seq
         Generating Tesla code
rot_mul:
   3746, Generating acc routine seq
         Generating Tesla code
rot_copy:
   3764, Generating acc routine seq
         Generating Tesla code
rot_transpose:
   3776, Generating acc routine seq
         Generating Tesla code
rot_apply:
   3793, Generating acc routine seq
         Generating Tesla code
vec_prod_func:
   3823, Generating acc routine seq
         Generating Tesla code
scalar_prod:
   3835, Generating acc routine seq
         Generating Tesla code
norm_func:
   3840, Generating acc routine seq
         Generating Tesla code
mccoordschange:
   3950, Generating acc routine seq
         Generating Tesla code
mccoordschange_polarisation:
   3982, Generating acc routine seq
         Generating Tesla code
normal_vec:
   4000, Generating acc routine seq
         Generating Tesla code
solve_2nd_order:
   4060, Generating acc routine seq
         Generating Tesla code
_randvec_target_circle:
   4109, Generating acc routine seq
         Generating Tesla code
_randvec_target_rect_angular:
   4176, Generating acc routine seq
         Generating Tesla code
_randvec_target_rect_real:
   4254, Generating acc routine seq
         Generating Tesla code
kiss_srandom:
   4527, Generating acc routine seq
         Generating Tesla code
kiss_random:
   4538, Generating acc routine seq
         Generating Tesla code
_hash:
   4565, Generating acc routine seq
         Generating Tesla code
fast_kiss:
   4574, Generating acc routine seq
         Generating Tesla code
_randnorm2:
   4643, Generating acc routine seq
         Generating Tesla code
_gaussian_double:
   4653, Generating acc routine seq
         Generating Tesla code
_randtriangle:
   4667, Generating acc routine seq
         Generating Tesla code
_uniform_double:
   4674, Generating acc routine seq
         Generating Tesla code
_rand01:
   4683, Generating acc routine seq
         Generating Tesla code
_randpm1:
   4692, Generating acc routine seq
         Generating Tesla code
_rand0max:
   4701, Generating acc routine seq
         Generating Tesla code
_randminmax:
   4709, Generating acc routine seq
         Generating Tesla code
mcsetstate:
   5295, Generating acc routine seq
         Generating Tesla code
mcgetstate:
   5325, Generating acc routine seq
         Generating Tesla code
mcgenstate:
   5347, Generating acc routine seq
         Generating Tesla code
mcrestore_neutron:
   5386, Generating acc routine seq
         Generating Tesla code
inside_rectangle:
   5411, Generating acc routine seq
         Generating Tesla code
box_intersect:
   5429, Generating acc routine seq
         Generating Tesla code
cylinder_intersect:
   5545, Generating acc routine seq
         Generating Tesla code
sphere_intersect:
   5601, Generating acc routine seq
         Generating Tesla code
plane_intersect:
   5625, Generating acc routine seq
         Generating Tesla code
Table_Index:
   6527, Generating acc routine seq
         Generating Tesla code
Table_Value:
   6596, Generating acc routine seq
         Generating Tesla code
Table_Value2d:
   6676, Generating acc routine seq
         Generating Tesla code
Table_Interp1d:
   7111, Generating acc routine seq
         Generating Tesla code
Table_Interp1d_nearest:
   7128, Generating acc routine seq
         Generating Tesla code
Table_Interp2d:
   7147, Generating acc routine seq
         Generating Tesla code
StdReflecFunc:
   7244, Generating acc routine seq
         Generating Tesla code
TableReflecFunc:
   7300, Generating acc routine seq
         Generating Tesla code
init:
  10107, Generating update device(_Origin_var)
  10108, Generating update device(_Source_var)
  10109, Generating update device(_D0_Source_var)
  10110, Generating update device(_SC1_var)
  10111, Generating update device(_D1_SC1_Out_var)
  10112, Generating update device(_As1_var)
  10113, Generating update device(_As2_var)
  10114, Generating update device(_As3_var)
  10115, Generating update device(_As4_var)
  10116, Generating update device(_D2_A4_var)
  10117, Generating update device(_Mono_Cradle_var)
  10118, Generating update device(_PG1Xtal_var)
  10119, Generating update device(_Mono_Out_var)
  10120, Generating update device(_D4_SC2_In_var)
  10121, Generating update device(_SC2_var)
  10122, Generating update device(_D5_SC2_Out_var)
  10123, Generating update device(_Sample_Cradle_var)
  10124, Generating update device(_Sample_Out_var)
  10125, Generating update device(_Sample_var)
  10126, Generating update device(_D7_SC3_In_var)
  10127, Generating update device(_SC3_var)
  10128, Generating update device(_D8_SC3_Out_var)
  10129, Generating update device(_Ana_Cradle_var)
  10130, Generating update device(_PG2Xtal_var)
  10131, Generating update device(_Ana_Out_var)
  10132, Generating update device(_D10_SC4_In_var)
  10133, Generating update device(_SC4_var)
  10134, Generating update device(_He3H_var)
  10138, Generating update device(_instrument_var)
class_Progress_bar_trace:
  10175, Generating acc routine seq
         Generating Tesla code
class_Source_simple_trace:
  10243, Generating acc routine seq
         Generating Tesla code
class_PSD_monitor_trace:
  10326, Generating acc routine seq
         Generating Tesla code
class_Guide_trace:
  10384, Generating acc routine seq
         Generating Tesla code
class_Slit_trace:
  10523, Generating acc routine seq
         Generating Tesla code
class_Monochromator_flat_trace:
  10552, Generating acc routine seq
         Generating Tesla code
class_V_sample_trace:
  10723, Generating acc routine seq
         Generating Tesla code
raytrace:
  10933, Generating acc routine seq
         Generating Tesla code
raytrace_all:
  11475, Generating Tesla code
      11476, #pragma acc loop gang, vector(128) /* blockIdx.x threadIdx.x */
  11475, Local memory used for particleN
raytrace_all_funnel:
  11520, Generating Tesla code
      11521, #pragma acc loop gang, vector(128) /* blockIdx.x threadIdx.x */
  11520, Generating implicit copyout(particles[:innerloop])
  11534, Generating Tesla code
      11535, #pragma acc loop gang, vector(128) /* blockIdx.x threadIdx.x */
  11534, Local memory used for _particle_save
         Generating implicit copy(.I0001,.I0004)
  11554, Generating Tesla code
      11555, #pragma acc loop gang, vector(128) /* blockIdx.x threadIdx.x */
  11554, Local memory used for _particle_save
         Generating implicit copy(.I0001,.I0004)
  11574, Generating Tesla code
      11575, #pragma acc loop gang, vector(128) /* blockIdx.x threadIdx.x */
  11574, Local memory used for _particle_save
         Generating implicit copy(.I0004,.I0001)
  11594, Generating Tesla code
      11595, #pragma acc loop gang, vector(128) /* blockIdx.x threadIdx.x */
  11594, Local memory used for _particle_save
         Generating implicit copy(.I0001,.I0004)
  11614, Generating Tesla code
      11615, #pragma acc loop gang, vector(128) /* blockIdx.x threadIdx.x */
  11614, Local memory used for _particle_save
         Generating implicit copy(.I0004,.I0001)
  11634, Generating Tesla code
      11635, #pragma acc loop gang, vector(128) /* blockIdx.x threadIdx.x */
  11634, Local memory used for _particle_save
         Generating implicit copy(.I0004,.I0001)
  11654, Generating Tesla code
      11655, #pragma acc loop gang, vector(128) /* blockIdx.x threadIdx.x */
  11654, Local memory used for _particle_save
         Generating implicit copy(.I0004,.I0001)
  11674, Generating Tesla code
      11675, #pragma acc loop gang, vector(128) /* blockIdx.x threadIdx.x */
  11674, Local memory used for _particle_save
         Generating implicit copy(.I0001,.I0004)
  11694, Generating Tesla code
      11695, #pragma acc loop gang, vector(128) /* blockIdx.x threadIdx.x */
  11694, Local memory used for _particle_save
         Generating implicit copy(.I0004,.I0001)
  11714, Generating Tesla code
      11715, #pragma acc loop gang, vector(128) /* blockIdx.x threadIdx.x */
  11714, Local memory used for _particle_save
         Generating implicit copy(.I0004,.I0001)
  11734, Generating Tesla code
      11735, #pragma acc loop gang, vector(128) /* blockIdx.x threadIdx.x */
  11734, Local memory used for _particle_save
         Generating implicit copy(.I0004,.I0001)
  11751, Generating Tesla code
      11752, #pragma acc loop gang, vector(128) /* blockIdx.x threadIdx.x */
  11751, Local memory used for _particle_save
         Generating implicit copy(.I0004,.I0001)
  11771, Generating Tesla code
      11772, #pragma acc loop gang, vector(128) /* blockIdx.x threadIdx.x */
  11771, Local memory used for _particle_save
         Generating implicit copy(.I0004,.I0001)
  11788, Generating Tesla code
      11789, #pragma acc loop gang, vector(128) /* blockIdx.x threadIdx.x */
  11788, Local memory used for _particle_save
         Generating implicit copy(.I0004,.I0001)
  11808, Generating Tesla code
      11809, #pragma acc loop gang, vector(128) /* blockIdx.x threadIdx.x */
  11808, Local memory used for _particle_save
         Generating implicit copy(.I0004,.I0001)
  11828, Generating Tesla code
      11829, #pragma acc loop gang, vector(128) /* blockIdx.x threadIdx.x */
  11828, Local memory used for _particle_save
         Generating implicit copy(.I0001,.I0004)
  11848, Generating Tesla code
      11849, #pragma acc loop gang, vector(128) /* blockIdx.x threadIdx.x */
  11848, Local memory used for _particle_save
         Generating implicit copy(.I0004,.I0001)
  11865, Generating Tesla code
      11866, #pragma acc loop gang, vector(128) /* blockIdx.x threadIdx.x */
  11865, Local memory used for _particle_save
         Generating implicit copy(.I0004,.I0001)
  11882, Generating Tesla code
      11883, #pragma acc loop gang, vector(128) /* blockIdx.x threadIdx.x */
  11882, Local memory used for _particle_save
         Generating implicit copy(.I0004,.I0001)
  11902, Generating Tesla code
      11903, #pragma acc loop gang, vector(128) /* blockIdx.x threadIdx.x */
  11902, Local memory used for _particle_save
         Generating implicit copy(.I0004,.I0001)
  11922, Generating Tesla code
      11923, #pragma acc loop gang, vector(128) /* blockIdx.x threadIdx.x */
  11922, Local memory used for _particle_save
         Generating implicit copy(.I0004,.I0001)
  11942, Generating Tesla code
      11943, #pragma acc loop gang, vector(128) /* blockIdx.x threadIdx.x */
  11942, Local memory used for _particle_save
         Generating implicit copy(.I0004,.I0001)
  11962, Generating Tesla code
      11963, #pragma acc loop gang, vector(128) /* blockIdx.x threadIdx.x */
  11962, Local memory used for _particle_save
         Generating implicit copy(.I0004,.I0001)
  11979, Generating Tesla code
      11980, #pragma acc loop gang, vector(128) /* blockIdx.x threadIdx.x */
  11979, Local memory used for _particle_save
         Generating implicit copy(.I0004,.I0001)
  11999, Generating Tesla code
      12000, #pragma acc loop gang, vector(128) /* blockIdx.x threadIdx.x */
  11999, Local memory used for _particle_save
         Generating implicit copy(.I0004,.I0001)
  12016, Generating Tesla code
      12017, #pragma acc loop gang, vector(128) /* blockIdx.x threadIdx.x */
  12016, Local memory used for _particle_save
         Generating implicit copy(.I0004,.I0001)
  12036, Generating Tesla code
      12037, #pragma acc loop gang, vector(128) /* blockIdx.x threadIdx.x */
  12036, Local memory used for _particle_save
         Generating implicit copy(.I0004,.I0001)
  12056, Generating Tesla code
      12057, #pragma acc loop gang, vector(128) /* blockIdx.x threadIdx.x */
  12056, Local memory used for _particle_save
         Generating implicit copy(.I0004,.I0001)
  12074, Generating Tesla code
      12075, #pragma acc loop gang, vector(128) /* blockIdx.x threadIdx.x */
finally:
  12319, Generating update self(_Origin_var)
  12320, Generating update self(_Source_var)
  12321, Generating update self(_D0_Source_var)
  12322, Generating update self(_SC1_var)
  12323, Generating update self(_D1_SC1_Out_var)
  12324, Generating update self(_As1_var)
  12325, Generating update self(_As2_var)
  12326, Generating update self(_As3_var)
  12327, Generating update self(_As4_var)
  12328, Generating update self(_D2_A4_var)
  12329, Generating update self(_Mono_Cradle_var)
  12330, Generating update self(_PG1Xtal_var)
  12331, Generating update self(_Mono_Out_var)
  12332, Generating update self(_D4_SC2_In_var)
  12333, Generating update self(_SC2_var)
  12334, Generating update self(_D5_SC2_Out_var)
  12335, Generating update self(_Sample_Cradle_var)
  12336, Generating update self(_Sample_Out_var)
  12337, Generating update self(_Sample_var)
  12338, Generating update self(_D7_SC3_In_var)
  12339, Generating update self(_SC3_var)
  12340, Generating update self(_D8_SC3_Out_var)
  12341, Generating update self(_Ana_Cradle_var)
  12342, Generating update self(_PG2Xtal_var)
  12343, Generating update self(_Ana_Out_var)
  12344, Generating update self(_D10_SC4_In_var)
  12345, Generating update self(_SC4_var)
  12346, Generating update self(_He3H_var)
  12348, Generating update self(_instrument_var)
PGC/x86-64 Linux 19.4-0: compilation completed with warnings
```

On an interactive node (e.g. via voltash command) the binary executes normally, that is:
```
nodename(username) $ ./BNL_H8.out -n1e8 lambda=2.36 -dmy_dir 
Instrument:     BNL_H8 on n-62-20-1.
Monochromator : DM = 3.3539
A1 = 20.60, A2 = 41.20 (deg)
Ki = 2.662 Angs-1 Energy = 14.69 meV
Velocity = 1676 m/s, lambda = 2.36 Angs
[BNL_H8] Initialize

Save [BNL_H8]
Detector: D0_Source_I=0.00316469 D0_Source_ERR=1.39388e-06 D0_Source_N=5.15476e+06 "D0_Source.psd"
Detector: D1_SC1_Out_I=0.0204115 D1_SC1_Out_ERR=3.53868e-06 D1_SC1_Out_N=3.3459e+07 "D1_SC1_Out.psd"
Detector: D2_A4_I=0.0137503 D2_A4_ERR=2.90472e-06 D2_A4_N=2.2573e+07 "D2_A4.psd"
Detector: D4_SC2_In_I=0.00154987 D4_SC2_In_ERR=9.75286e-07 D4_SC2_In_N=2.56212e+06 "D4_SC2_In.psd"
Detector: D5_SC2_Out_I=0.00121189 D5_SC2_Out_ERR=8.62348e-07 D5_SC2_Out_N=2.01959e+06 "D5_SC2_Out.psd"
Detector: D7_SC3_In_I=1.24521e-07 D7_SC3_In_ERR=2.24855e-10 D7_SC3_In_N=336749 "D7_SC3_In.psd"
Detector: D8_SC3_Out_I=2.38721e-08 D8_SC3_Out_ERR=9.90139e-11 D8_SC3_Out_N=63914 "D8_SC3_Out.psd"
Detector: D10_SC4_In_I=1.29521e-09 D10_SC4_In_ERR=2.31474e-11 D10_SC4_In_N=3443 "D10_SC4_In.psd"
Detector: He3H_I=1.0102e-09 He3H_ERR=2.04559e-11 He3H_N=2679 "He3.psd"

Finally [BNL_H8: my_dir]. Time: 431400 [h] 
```

Measure wall clock time using time:
```
nodename(username) $ time ./BNL_H8.out -n1e8 lambda=2.36 -dmy_dir2
Instrument:     BNL_H8 on n-62-20-1.
Monochromator : DM = 3.3539
A1 = 20.60, A2 = 41.20 (deg)
Ki = 2.662 Angs-1 Energy = 14.69 meV
Velocity = 1676 m/s, lambda = 2.36 Angs
[BNL_H8] Initialize

Save [BNL_H8]
Detector: D0_Source_I=0.00316628 D0_Source_ERR=1.39424e-06 D0_Source_N=5.15736e+06 "D0_Source.psd"
Detector: D1_SC1_Out_I=0.0204134 D1_SC1_Out_ERR=3.53884e-06 D1_SC1_Out_N=3.34622e+07 "D1_SC1_Out.psd"
Detector: D2_A4_I=0.0137538 D2_A4_ERR=2.90509e-06 D2_A4_N=2.2579e+07 "D2_A4.psd"
Detector: D4_SC2_In_I=0.00155039 D4_SC2_In_ERR=9.75448e-07 D4_SC2_In_N=2.56339e+06 "D4_SC2_In.psd"
Detector: D5_SC2_Out_I=0.00121155 D5_SC2_Out_ERR=8.62226e-07 D5_SC2_Out_N=2.0193e+06 "D5_SC2_Out.psd"
Detector: D7_SC3_In_I=1.24184e-07 D7_SC3_In_ERR=2.2455e-10 D7_SC3_In_N=335859 "D7_SC3_In.psd"
Detector: D8_SC3_Out_I=2.39021e-08 D8_SC3_Out_ERR=9.91055e-11 D8_SC3_Out_N=63976 "D8_SC3_Out.psd"
Detector: D10_SC4_In_I=1.26222e-09 D10_SC4_In_ERR=2.28589e-11 D10_SC4_In_N=3354 "D10_SC4_In.psd"
Detector: He3H_I=9.70538e-10 He3H_ERR=2.00144e-11 He3H_N=2591 "He3.psd"

Finally [BNL_H8: my_dir2]. Time: 431400 [h] 

real	0m1.589s
user	0m0.552s
sys	0m0.587s
```

Get profiling output:
```
hostname(username) $ nsys profile ./BNL_H8.out -n1e8 lambda=2.36 -dmy_dir3

**** collection configuration ****
	force-overwrite = false
	stop-on-exit = true
	export_sqlite = false
	stats = false
	capture-range = none
	stop-on-range-end = false
	delay = 0 seconds
	duration = 0 seconds
	kill = signal number 15
	inherit-environment = true
	show-output = true
	wait = all
	application command = ./BNL_H8.out
	application arguments = -n1e8 lambda=2.36 -dmy_dir3 
	application working directory = /zhome/68/5/1000184454/test
	NVTX profiler range trigger = 
	NVTX profiler domain trigger = 
	environment variables:

	application configuration
	    sample_cpu = true
	    backtrace_method = lbr
	    trace_cublas = false
	    trace_cuda = true
	    trace_cudnn = false
	    trace_nvtx = true
	    trace_mpi = false
	    trace_openacc = false
	    trace_vulkan = false
	    trace_opengl = true
	    trace_osrt = true
	    osrt-threshold = 0 nanoseconds
	    cudabacktrace = false
	    cudabacktrace-threshold = 0 nanoseconds
	    trace-fork-before-exec = false
	   profile_processes = tree

	system configuration
	    Beta: ftrace events:
	    ftrace-keep-user-config = false
	    trace-GPU-context-switch = false

	Collecting data...
Instrument:     BNL_H8 on n-62-20-1.
Monochromator : DM = 3.3539
A1 = 20.60, A2 = 41.20 (deg)
Ki = 2.662 Angs-1 Energy = 14.69 meV
Velocity = 1676 m/s, lambda = 2.36 Angs
[BNL_H8] Initialize

Save [BNL_H8]
Detector: D0_Source_I=0.00316671 D0_Source_ERR=1.39433e-06 D0_Source_N=5.15805e+06 "D0_Source.psd"
Detector: D1_SC1_Out_I=0.0204119 D1_SC1_Out_ERR=3.53871e-06 D1_SC1_Out_N=3.34595e+07 "D1_SC1_Out.psd"
Detector: D2_A4_I=0.0137486 D2_A4_ERR=2.90454e-06 D2_A4_N=2.25704e+07 "D2_A4.psd"
Detector: D4_SC2_In_I=0.00154838 D4_SC2_In_ERR=9.74817e-07 D4_SC2_In_N=2.5598e+06 "D4_SC2_In.psd"
Detector: D5_SC2_Out_I=0.0012103 D5_SC2_Out_ERR=8.6178e-07 D5_SC2_Out_N=2.01721e+06 "D5_SC2_Out.psd"
Detector: D7_SC3_In_I=1.24163e-07 D7_SC3_In_ERR=2.24566e-10 D7_SC3_In_N=335377 "D7_SC3_In.psd"
Detector: D8_SC3_Out_I=2.37247e-08 D8_SC3_Out_ERR=9.86484e-11 D8_SC3_Out_N=63495 "D8_SC3_Out.psd"
Detector: D10_SC4_In_I=1.21353e-09 D10_SC4_In_ERR=2.24508e-11 D10_SC4_In_N=3198 "D10_SC4_In.psd"
Detector: He3H_I=9.35548e-10 He3H_ERR=1.97262e-11 He3H_N=2464 "He3.psd"

Finally [BNL_H8: my_dir3]. Time: 431400 [h] 
	Generating the /zhome/68/5/1000184454/test/report1.qdstrm file.
	Saving diagnostics...
	Saving qdstrm file to disk...
	Finished saving file.


Importing [===============================================================100%]
Saved report file to "/zhome/68/5/1000184454/test/report1.qdrep"
```

Looking at the report data is easiest by installing [NVIDIA's NSIGHT SYSTEMS](https://www.developer.nvidia.com/nsight-systems) to your own machine and scp back the file... (Peter has downloaded the current version for the different OS'es.