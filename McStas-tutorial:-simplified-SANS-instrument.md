In this tutorial, you will write a simplified SANS instrument. When you have completed this tutorial, you will have learned the basics of mcstas.

* Requirements: mcstas 2.2a.

#### Getting started

* cd to your workind directory and run "mcgui-py" in a terminal (or the mcstas command line environment on Windows)
* Select the menu "File -> New Instrument..." to create a new instrument (or click Edit/New if you are using mcgui rather than mcgui-py). You might name your instrument something like: <code>tutorial_SANS</code>. The <code>.instr</code> ending required for all mcstas instrument files will be added automatically. 
* Open the instrument editor (it may already be open).
* If the instrument is blank, you should copy-paste the following instrument template into the instrument editor: [[template_instrument_basic]].
* Header top: Replace (instrument name) with your instrument name.
* Instrument body: After the words "<code>DEFINE INSTRUMENT</code>" just below the header section, replace the text with your instrument name. You may delete the parameter definition <code>Par1=1</code> inside the parentheses, or leave it. The parenthesis is required. (Example: "<code>DEFINE INSTRUMENT tutorial_SANS()</code>")
* Fill out/delete/ignore the rest of the instrument header section.
* Press ctr-s to save.

#### Instrument sketch

Scientists often imagine an idealized vision of their instrument. As a computer program, mcstas only understands lines of coded text.

Each component has a unique "name" in addition to its "type", and the words in the sketch refer to the type. The numbers in parenthesis indicate the relative distances between components.

![Sketch of a simplified SANS instrument](https://github.com/McStasMcXtrace/McCode/blob/master/doc/tutorial_SANS/tut_01.png)

#### Inserting components

* Put the cursor in the middle of the instrument body (a couple of lines below the Progress_bar). 

* Go to the menu "Insert -> Optics" and select "Arm". Name the Arm "<code>arm_source</code>". (And enter a zero in each of the spaces in AT(  ,  ,  ) if you are using mcgui rather than mcgui-py.) Position should be <code>RELATIVE origin</code> rather than <code>RELATIVE PREVIOUS</code>, since <code>origin</code> is the name of the <code>Progress_bar</code> above the Arm. Click "Insert".

* You can delete all lines that start with <code>ROTATED</code>.

Now insert the following components sequentially. Give each component a unique name. The relative z-positions are given by the sketch above.

* "Insert -> Source -> Source_simple". Use the parameters <code>radius=0.02</code>, <code>dist=3</code>, <code>focus_xy=0.01</code>, <code>focus_yh=0.01</code>, <code>lambda0=6</code>, <code>dlambda=0.05</code> and <code>flux=1E8</code>. After you have inserted the component, you must delete all other parameters! (Delete these: <code>yheight</code>, <code>xwidth</code>, <code>E0</code>,<code>dE</code>,<code>gauss</code>,<code>target_index</code>.) And you must also delete the excess comma between the last parameter and the exit parentheses. Remember to check the right distance in the z direction to the previous component, and delete the line starting with <code>ROTATED</code>.

* "Insert -> Optics -> Slit" twice, make them of  <code>radius=0.005</code> and delete the rest of the parameters (including the excess comma), as above. Select a different name for each slit. Position the slits correctly in the z direction according to the sketch.

* Press ctr-s to save.

* "Insert -> Contrib -> SANSspheres". Use the default values for <code>R</code>. Use <code>xwidth=0.01</code>, <code>yheight=0.01</code>, <code>zdepth=0.005</code>, <code>SampleToDetectorDistance=3.8</code> and <code>DetectorRadius=1</code>. Delete all other parameters.

* "Insert -> Optics -> Beamstop". Use <code>radius=0.02</code> and delete all other parameters after inserting the component.

* "Insert -> Monitor -> PSD_monitor". Use <code>nx=128</code>, <code>ny=128</code>, <code>filename="PSD_mon.dat"</code>, <code>xwidth=1.2</code> and <code>yheight=1.2</code>. Delete the rest. WARNING: the <code>filename</code> value must be in quotes <code>"..."</code>!

* "Insert -> Monitor -> L_monitor". Make it the same as the PSD monitor above (but use a new filename, also in quotes). Use <code>nL=1000</code>, , <code>Lmin=5.5</code> and <code>Lmax=6.5</code>.

* "Insert -> Contrib -> PSD_monitor_rad". Use <code>filename="psd_rad.dat"</code>, <code>filename_av="psd_rad_av.dat"</code> and <code>rmax=0.6</code>.

* "Insert -> Contrib -> SANSQMonitor". Use <code>RFilename="RDetector"</code>, <code>qFilename="QDetector"</code>, <code>NumberOfBins=100</code>, <code>RadiusDetector=0.6</code> and <code>DistanceFromSample=5.8</code>.

* Press ctr-s to save. 

Keep reading to learn a few mcstas tricks and tips which may help you debug your instrument. If results do not appear, it is probably due to small yet typical mistakes in the code.

You may also skip directly to the "Simulate and Plot" section. Here's is the link to the solution that works (tested with mcstas 2.2). --> [[tutorial_SANS.instr]].

**A few notes:** 

As you may have gleamed from the sketch above, mcstas requires a couple of "virtual" components that don't seem to do anything, such as "Progress_bar()" and "Arm()". These do indeed not affect the simulated neutrons, but they take the place of the timers and gears-and-wheels of real life instruments. mcstas also gives you the option of measuring anything, anywhere, by means of monitors. This is a very convenient way to check various properties of the propagated neutrons at various places of the beamline, before and after the sample, etc.

Components are usually laid out RELATIVE to one another. This means that if a component changes position or orientation, all of the components down the line also translate and/or rotate accordingly. This is particularly useful for variable collimation, sample and detector distances, or for defining the rotational axes of spectrometers.

**A few extras:**

Take a look at your sample definition. If you put the word <code>SPLIT</code> before the word <code>COMPONENT</code>, this will significantly improve statistics for your simulations below.

Debugging mcstas instruments takes place by pressing "Run" and then seeing what happens in the "Simulation" tab in the main mcgui-py window. If you see strange messages with errors and linenumbers, something is amiss. Use this information to look at your instrument and try to spot errors and correct them. It's usually things along the lines of a misplaced comma, the use of non-unique component names, or illegal positioning of components relative to one another (see below).

**Headache removers:**

* All components must have unique names, although components of the same type are often allowed.
* Neutrons are propagated along Z-axis.
* Components may NOT be placed on top of each other. This is why we put a very small space between them instead (see above). Exception: Arm() and Progress_bar() are exceptions to the above.
* Warning: Only a single Progress_bar is allowed in your instrument definition.
* Warning: Only a single neutron source is allowed.
* Components must be placed chronologically from the neutron's perspective, and sequentially from the mcstas instrument definition perspective. 
* When referencing component names to specify the position of other components down the line, you must reference to the component name, NOT the component type. A common error.
* Each and every monitor MUST have a "filename="some_file.dat" parameter value, because that part isn't automatic.

#### Run a simulation and plot results

If you get errors simulating, or if nothing happens when you click Plot, then refer to the tested example above.

* In the mcgui-py main window, click "Run...". A dialog box will open. Set the number of neutrons to 10000000 (10^8). Click "Start".

* After some time you will see that the simulation has completed. 

* Press "Plot". Press "l" to view your results in log scale. You should now be able to witness the characteristic "rings" of the simulated SANS results.

* Press q AND close the window with the mouse to exit pgplot.

You have now completed this simple tutorial, and you should be able to create and/or modify your instruments, and run simulations. 

One of the best places to look for inspiration and working code snippets is in the library of instruments that are distributed with mcstas. These are accessed through the menu "File -> New from Template...".