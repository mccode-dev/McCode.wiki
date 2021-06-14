1) If there are any “local” components used in the instrument, these must be adopted frist:

	- All DEFINITION parameters must be removed:
		a) normal numeric ones are no issue, can be transferred to SETTING parameters without issues
		b) So can strings of the “string” type
		c) Pointers/lists should be handled with the new vector type

	- The DECLARE section needs adjustments so that
		a) It only contains declarations without initialisation (init part goes in INITIALIZE)
		b) variables in the DECLARE section must be present with type on line by line, i.e. 
					```
                                        DECLARE %{
						double a,b;  
					%}```
					must become
					```
                                        DECLARE %{
						double a;
						double b;  
					%}```
		c) If there are any functions in DECLARE these must be moved to SHARE.
		d) If such functions are used in TRACE they, they will need a #pragma acc routine  - if they are to be GPU-compatible
		e) Any function that uses e.g. rand01() inside must have a footprint that includes _class_particle* _particle for forwarding RNG information
	
	- If the component is to be used on GPU and uses external libraries in TRACE, one must either
		a) Find a way to do the library-work in INTIALIZE + FINALLY
		b) Mark the component NOACC in the header - which means that it will execute on CPU only
	
	- … and then there may be further work in TRACE to ensure that DECLARE-parameters are not used to store particle-derived information...



2) In the instrument the work is typically less hard
	- Any “flag” oriented DECLARE variable, i.e. things ala  
		EXTEND %{
			flag = SCATTERED;
		%}
		must be moved to be declared as a USERVAR, i.e. moved from DECLARE to USERVARS:
		USERVARS %{
			int flag;
		%}

	-  DECLARE-based functions used in TRACE / EXTEND / WHEN will need a #pragma acc routine  - if they are to be GPU-compatible
		Any such function that uses e.g. rand01() inside must have a footprint that includes _class_particle* _particle for forwarding RNG information

	- If instrument input-parameters are used in e.g. WHEN or EXTEND these must be called using INSTRUMENT_GETPAR(variablename) 
		(Often these will be present as mcipvariablename in McStas 2)

	- If Monitor_nD instances are present that use user1, user2, user3, the names should be defined as strings in the COMPONENT instance, i.e.

		COMPONENT A = Monitor_nD(…., user1=flag) should become  COMPONENT A = Monitor_nD(…., user1=“flag")
		
	- If non-flag DECLARE variables are to be used in WHEN or EXTEND on a GPU, these need to become global variables like this
		DECLARE %{
			double myvar;
			#pragma acc declare create(myvar)
		%}
		INITIALIZE %{
			myvar=5;
			#pragma acc update device(myvar)
		%}


3) If compilation still fails, feel free to write me or mcstas-users@mcstas.org an email including instruments and comps :)
