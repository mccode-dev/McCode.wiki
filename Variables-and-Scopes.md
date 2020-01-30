Jan. 22nd, 2020.

The table below describes the variables and parameters that can be defined inthe McCode meta language, and the role they play in the generated code. This is not exhaustive, but describes the most important cases - and conditions for possible name clashes in cogen3.

| what | where | symbol C scope | alternative access |
| --- | --- | --- | --- |
| instrument parameter | instr file DEFINE | insrument section of <code>init</code>  <code>finally</code> functions | <code>INSTRUMENT_GETPAR</code> macro, instrument->_parameters.<code>varname</code> |
| instrument variable | instr file DECLARE | global | symbol may be overridden locally by instr or comp pars, uservars or local variables |
| user variable | instr file USERVARS | EXTEND section of comp trace functions, and cogen'd <code>raytrace</code> functions | _particle-><code>varname</code> from component trace or cogen'd <code>raytrace</code> functions |
| component parameter | comp file DEFINE | component <code>init</code>, <code>trace</code>, <code>finally</code>, <code>save</code> and <code>display</code> functions (when called with the appropriate comp var) | <code>MC_GETPAR3</code> macro, _<code>compname</code>->_parameters.<code>varname</code> |
| component variable | comp file DECLARE | none | <code>_comp->_parameters.var</code> or MC_GETPAR(3) macro |
| component OUTPUT par | comp file DEFINE | as comp var | as comp par |
| component share code | comp file SHARE | global | symbols may be overridden locally by instr or comp pars, uservars or local variables |
