** Under construction **

Due to structural changes in the underlying McStas system between the McStas 2.x and 3.x series, all instruments using the Union subsystem need two new components added to work in McStas 3.x:

```
/* To be included before any other Union comps: */
COMPONENT init = Union_init()
AT (0,0,0) ABSOLUTE
```
and

```
/* To be included as the very last Union comp: */
COMPONENT stop = Union_stop()
AT (0,0,0) ABSOLUTE
```