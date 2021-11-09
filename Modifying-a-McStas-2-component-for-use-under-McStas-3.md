1. All DEFINITION parameters must be removed.
  a) normal double/int/numeric ones are no issue, they can be transferred to SETTING parameters without issues
  b) So can strings of the “string” type
  c) Pointers/lists should be handled with the new vector type
2. The DECLARE section needs adjustments so that
  a) It only contains declarations without initialisation (init part goes in INITIALIZE)
  b) variables in the DECLARE section must be present with type on line by line, i.e. 
```
  DECLARE %{
    double a,b;  
  %}
```
  must become
```
  DECLARE %{
    double a;
    double b;  
%}
```
  c) If there are any functions in DECLARE these must be moved to SHARE.
  d) If such functions are used in TRACE they, they will need a ```#pragma acc routine```  - if they are to be GPU-compatible
  e) Any function that uses e.g. rand01() inside must have a footprint that includes ```_class_particle* _particle``` for forwarding RNG information
- If the component is to be used on GPU and uses external libraries in TRACE, one must either
  a) Find a way to do the library-work in INTIALIZE + FINALLY
  b) Mark the component NOACC in the header - which means that it will execute on CPU only
- … and then there may be further work in TRACE to ensure that DECLARE-parameters are not used to store particle-derived information...
