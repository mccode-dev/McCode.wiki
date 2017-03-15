This version of mcdisplay presents a 2D view of the instrument from the three cardinal directions. It is also called McDisplay-2D. This tool can be used to validate your instrument file - do the components appear where you intended them to?

![](https://github.com/McStasMcXtrace/McCode/blob/master/tools/Python/doc/mcdisplay_2d.png)

Particle rays: Using this tool, you can inspect example particle rays, cycle the rays by pressing 'space'. This is also an important validation tool for component writers, and a quick validation method for the instrument simulation setup.

Zoom and navigation: It is easy to zoom in on details by using the mouse wheel, or holding the right-mouse button while moving the mouse (meta-click on some platforms). To expand one of the three projections  to full window size, click on it. Use right-click to return (meta-click on some platforms).

Component names: To display component names in a dialogue, press 'h' or 'F1'. To exit mcdisplay, press 'q'. You can also dump png and svg files to disk - read the help text presented in the overview plot for details.

***

Time of Flight mode: 

Call mcdisplay with --tof (--TOF or --ToF) to enter time of flight mode in a t-z plot. This will plot the instrument as a set of horizontal lines, and particles as rays in time, with scatter, absorb and component intersection events as circular dots. This is a useful too to validate chopper setups, for example.

![](https://github.com/McStasMcXtrace/McCode/blob/master/tools/Python/doc/mcdisplay_tof.png)

Component drawing: Full lines are component POS z coordinates. The dotted lines represent bounding-box min and max values of the component.

Component names: Press F1/h to see how component names match colours of lines in the plot.