Example component header, taken from Beamstop.comp:

<pre>/*******************************************************************************
*
* McStas, neutron ray-tracing package
*         Copyright 1997-2002, All rights reserved
*         Risoe National Laboratory, Roskilde, Denmark
*         Institut Laue Langevin, Grenoble, France
*
* Component: Beamstop
*
* %ID
*
* Written by: Kristian Nielsen
* Date: January 2000
* Origin: Risoe
*
* Rectangular/circular beam stop.
*
* %D
* A simple rectangular or circular beam stop.
* Infinitely thin and infinitely absorbing.
* The beam stop is by default rectangular. You may either
* specify the radius (circular shape), or the rectangular bounds.
*
* Example: Beamstop(xmin=-0.05, xmax=0.05, ymin=-0.05, ymax=0.05)
*          Beamstop(radius=0.1)
*
* <div class="latex">
* $\frac{\alpha}{\beta}$
* </div>
*
* %PAR
*
* INPUT PARAMETERS
*
* radius: [m]   radius of the beam stop in the z=0 plane, centered at Origo 
* xmin: [m]     Lower x bound 
* xmax: [m]     Upper x bound 
* ymin: [m]     Lower y bound 
* ymax: [m]     Upper y bound 
* xwidth: [m]   Width of beamstop (x). Overrides xmin, xmax. 
* yheight: [m]  Height of beamstop (y). Overrides ymin, ymax. 
*
* %L
*
* %END
*******************************************************************************/


DEFINE COMPONENT Beamstop

SETTING PARAMETERS (xmin=-0.05, xmax=0.05, ymin=-0.05, ymax=0.05,
xwidth=0, yheight=0, radius=0)
</pre>


Tips for writing a parseable mccode component header:

1. Ensure that the identifier `Component: Name` matches the filename (`Name.comp`) and the first code-line of `DEFINE COMPONENT Name`
2. All header lines should star with a `*`, except the first one shat starts with `/*` (c-style start comment-block). The last one should end by `*/` 
3. Fill in the `Written by:` (good practice is to include an email-adress), `Date:` and `Origin:` fields
4. Add a ‘short’ description line before the `%D` tag (will be listed on mcdoc overview page) and a longer description below the `%D` tag (will be visible on the actual component mcdoc page)
5. Add component input parameter description lines after `%P` and and before `%END`. Such lines should always be of the form
<pre>* parameter: [unit]  Descriptive information for parameter</pre>
6. Optionally add links (in `html` syntax) under `%L`
7. It is possible to include (limited) `LaTeX` formula-syntax in the %D long description, such as:
```
* <div class="latex">
* $\frac{\alpha}{\beta}$
* </div>
```
8. Please keep the lines for `SETTING PARAMETERS` free of any comments such as `// a comment`. Put such things within the input parameter lines! Example:
<pre>SETTING PARAMETERS (par1=1, int par2=0, string par3=“NULL”, vector par4={0,0,0,0})

### Checking your component doc header
You may use `mcdoc` with the `—-dir Directory` parameter to build components under `Directory`. Your own component developments / edited components should appear in the `Local components` table at the bottom of the generated `mcdoc` page.