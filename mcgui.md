This version of mcgui is based on python with PyQt4, and replaces the perl-based tool by the same name. It features more smooth ui elements, and some new features.

- Template instruments: From the file menu, the submenu "New from Template..." prompts you to save a copy of the "example" instrument file explicitely.

- Insert Components: From the editor, insert components via the "View" menu.

- Configuration Menu: File -> Configuration allows you to adjust which mcrun, mcplot and mcdisplay tools to use. These are all used via the "Run" dialogue. If you press "Ok", your selections for this session will not become persistent.

- Running McDisplay 1): To use mcdisplay in the most basic way, simply select Display-3D or Display-2D from the "Simulation" menu.

- Running McDisplay 2): To run mcdisplay in a more specific way, for example to enter non-default instrument values, run a simulation trace. Select the "Trace" option in from Simulation/Trace in the "Run Simulation..." dialogue, and reduce the Particle Count drastically. (100 trace particles is enough to show a few full traces, for many of the example instruments.)
