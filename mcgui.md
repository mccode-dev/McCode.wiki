The current "py" version of mcgui is based on Python3 with PyQt4. It is intended to replace the perl-based tool by the same name. It uses more practical ui elements, and has some new useful features.

- Template instruments: From the file menu, the submenu "New from Template..." prompts you to save a copy of the "example" instrument file explicitly. (The Perl tool automatically saved an instrument file in the current work directory.)

- Insert Components from library: If you have an open instrument in mcgui, enter the instrument editor by clicking the "Edit" button or using ctr-e. You can now insert components via the "View" menu. The interactive component definition tool will guide you through the process.

- Configuration Menu: File -> Configuration allows you to adjust which mcrun, mcplot and mcdisplay tools to use. These are all used via the "Run" dialogue. If you press "Ok", your selections for this session will not become persistent.

- Running mcdisplay 1): To use mcdisplay in the most basic way, simply select Display-3D or Display-2D from the "Simulation" menu.

- Running mcdisplay 2): To run mcdisplay more specifically in "expert" mode, run a simulation trace. This is how to enter non-default instrument values, for example. Select the "Trace" option in from Simulation/Trace in the "Run Simulation..." dialogue (or by pressing the "Run..." button). Reduce Particle Count drastically before starting the trace. (One hundred trace particles are enough to reach target for many of the example instruments.)

- Cancel a running simulation: If you accidentally started a simulation with 10^15 neutrons, you can halt it before it finishes without ruining anything. During sumulations, the "Run.." button transforms into a "Halt" button. Clicking this button will halt the simulation run.
