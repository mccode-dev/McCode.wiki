Jan. 22nd, 2020.

The table below describes the variables and parameters that can be defined inthe McCode meta language, and the role they play in the generated code. This is not exhaustive, but describes the most important cases - and conditions for possible name clashes in cogen3.

| what | where | use | symbol C scope | alternative access |
| --- | --- | --- | --- | --- |
| instr input par | instr file<br>DEFINE INSTRUMENT(type parname=default) | Runtime control |instrument section of <code>init</code>  <code>finally</code> code-generated functions | <code>INSTRUMENT_GETPAR()</code> macro, <br><code>instrument->_parameters.parname</code>, <br><code>_instrument_var.parameters.parname</code> |
| instr var | instr file DECLARE | Instrument variables,<br>comp init,<br>sim flow control,... | global<br>(For OpenACC/GPU use, add:<br><code>#pragma acc declare create(var)</code><br><code>#pragma acc update device(var)</code>)| symbol may be re-initialised locally via instr or comp pars, uservars or local variables |
| user var | instr / comp file USERVARS <br>(become part of <code>_particle</code>) | Pass particle-dependent info along instrument | EXTEND section of comp trace functions, and cogen'd <code>raytrace</code> functions | <code>_particle->varname</code> from component trace or cogen'd <code>raytrace</code> functions |
| comp par | comp file DEFINE | Comp initialisation | component <code>init</code>, <code>trace</code>, <code>finally</code>, <code>save</code> and <code>display</code> functions (when called with the appropriate comp var) | <code>COMP_GETPAR3(type, compname, par)</code>,<br><code>_compname->_parameters.par</code>,<br><code>COMP_GETPAR(compname,par)</code> for simple types|
| comp var | comp file DECLARE | Comp internal values<br>(pr. instance) |  none | <code>COMP_GETPAR3(type, compname, var)</code>,<br><code>_comp->_parameters.var</code>,<br><code>COMP_GETPAR(compname,var)</code> for simple types|
| comp share | comp file SHARE | Common structs / functions pr. comp class | global | symbols may be overridden locally by instr or comp pars, user vars or local variables |
