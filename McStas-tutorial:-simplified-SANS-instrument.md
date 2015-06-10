In this tutorial, you will write a simplified SANS instrument from scratch, simulate neutrons and transform the raw results into q-space. In the process, you will acquaint yourself with a few mcstas best practices. 

Instrument code examples will be provided for you to prevent you from getting stuck. When you have completed this tutorial, you will have learned the basics of the mcstas tool.

This tutorial uses the mcgui-py python tool for editing and simulating a basic, idealized instrument. The tool is a rewrite of the original and ever popular mcgui. The tool provides an easy interface for inserting components into your instrument, automatically giving you the right parameter names and default values, for your particular version of mcstas.

* Time: A couple of hours.
* Requirements: mcstas 2.2 or newer.

#### Getting started

* Run "mcgui-py" in a terminal (or the mcstas command line environment on Windows)
* Select the menu "File -> New..." to create a new instrument. (Tip: Create a new directory and put the instrument file inside it. This eases the work or keeping track of multiple instrument versions and simulation runs later on.)
* Open the instrument editor (it may already be open).
* If the instrument is blank, you should copy-paste the following instrument template into the instrument editor: [[template_instrument_basic]].
* Header - name your instrument: Replace the (instrument name) text at the top of the header section with the instrument name. (Example name: tutorial_SANS.)
* Body - define your instrument: After the words "DEFINE INSTRUMENT" just below the header section, replace the current text with your instrument name. You may delete the parameter definition (Par1=1) if you like, but the instrument name must always be followed by a paranthesies "()", otherwise it wont work. (Example: "DEFINE INSTRUMENT tutorial_SANS()")
* Fill out the rest of the instrument header sections (or just leave/delete them for this tutorial)

Now you are ready to design your instrument and think a little about how it should look and what components go into it.

#### Instrument sketch

Scientists may have an idealized vision of their instrument, which helps them imagine how it works and what it could do. However, as a computer program, mcstas only thinks in terms of lines of coded text. It looks modest, but really isn't: 

(instrument sketch here)

In a few sections, you'll be able to visualize the finished instrument and send neutron beams through it - live! But first, in the following sections you have to take good care that the coded text is 100% correct, otherwise it will not work. A single missing white-space, misplaced comma or inconsistent use of Capitalisation, will make the entire instrument incomprehensible to the instrument compiler. (Compile time errors are printed to the "Simulation" tab in the main window of mcgui... compile time is when you click "Run" or the "Compile Instrument" menu.)).

#### Inserting components

* Put the cursor below this section in the middle of the instrument body: 
<pre>COMPONENT origin = Progress_bar()
AT (0, 0, 0) ABSOLUTE
</pre>

* Go to the "Insert -> Optics" menu and select "Arm". Now enter the info you need. Name the arm something like "arm_source" perhaps. It should be located at <code>(0, 0, 1E-9)</code> rather than <code>(0, 0, 0)</code> and it should be <code>RELATIVE origin</code> rather than <code>RELATIVE ABSOLUTE</code>. You could also just make it <code>RELATIVE PREVIOUS</code>. Just leave the rotation as it is. Congrats! You've added your first component without reading any documentation what so ever!

* Now lay out the rest of the components one by one, as visualized in the sketch above. When you select "Insert -> Source -> Source_simple" or "Insert -> Optics -> Slit", for example, you are shown the relevant documentation for that component in the dialog window. This should help to figure out what parameters to use, and how to use them. (Please note that many of them may not required for the instrument to work.) 

* Place the components relative to eachother according to the sketch above.

* If you do get stuck or fed up, here is the link to the solution that works (tested with mcstas 2.2). --> [[tutorial_SANS.instr]]

A bit of Discussion: 

As you may have gleamed from the sketch above, mcstas requires a couple of "virtual" components that don't seem to do anything, such as "Progress_bar()" and "Arm()". These do indeed not affect the simulated neutrons, but they take the place of the stopwatches and gears-and-wheels of real life instruments. mcstas also gives you the option of measuring anything, anywhere, by means of monitors. This is a very convenient way to check various properties of the propagated neutrons at various places of the beamline, before and after the virtual sample.

Components are usually laid out RELATIVE to one another. We prefer to reference components to one another like this, because this means that if one changes position or orientation, all of the components down the line also translate and/or rotate accordingly. This is particularly useful for variable collimation, sample and detector distances, or for defining the rotational axes of spectrometers.

Each component instance has a "name" and a "type". For example, the source could have the name "source" and the type "Source_simple". YOU get to decide the name, but the type must be selected from a number of pre defined options - existing components that people have written over the years. For example, there are a number of sources available, you can find them in the menu "Insert -> Source -> ..." of the instrument editor.

Headache removals:

* Neutrons are propagated along Z-axis, because that is how the components are written.
* It is extremely important to note that components may NOT be placed on top of each other. This means that when you want components in essentially the same place, you can not have that. What you CAN have, is a very small space between them, for example the distance 1E-9 (m).
* Exception: Arm() is an exception to the above.
* Warning: Only a single Progress_bar is allowed in your instrument definition.
* Warning: Only a single neutron source is allowed, too. 
* Components MUST be placed chronologically from the neutron's perspective, and sequentially from mcstas instrument definition perspective. 
* When referencing components, we must reference to the component name, NOT the component type. A common error.
* Each and every monitor MUST have a "filename="myfilename" parameter value, because that part isn't automatic.