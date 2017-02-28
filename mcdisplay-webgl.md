mcdisplay-webgl:

This implementation features a webgl visualization of instruments and particle rays. It writes a few files into a self-consistent and portable folder, which can be interpreted by any (modern) browser. The particle rays are fixed once these files have been written.

- Ray colouring: The colours of the rays reflect particle momentum, but in a somewhat arbitrary way. The min and max values for the colour range are determined dynamically.

- Use the option "Keep rays" to accumulate particle rays, hereby creating a visualization of the typical paths through the instrument of rays of varying energies.
