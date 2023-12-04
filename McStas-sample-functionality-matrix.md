# McStas sample model functionality-matrix

# <img src="https://publicdomainvectors.org/photos/ryanlerch_Workman_Ahead_Roadsign.png" width=100> **!! Dec '23 RECONSTRUCTION in progress!!** <img src="https://publicdomainvectors.org/photos/ryanlerch_Workman_Ahead_Roadsign.png" width=100>

(Original master version was available at the
URL <https://confluence.esss.lu.se/display/MCSTAS/McStas+sample+model+functionality-matrix> )

Status of the McStas sample components, relevant for McStas 2.7 and 3.0
(Released December 2020)


<table>
<small>
<colgroup>
<col style="width: 2%" />
<col style="width: 17%" />
<col style="width: 12%" />
<col style="width: 11%" />
<col style="width: 9%" />
<col style="width: 9%" />
<col style="width: 9%" />
<col style="width: 10%" />
<col style="width: 8%" />
<col style="width: 8%" />
</colgroup>
<thead>
<tr class="header">
<th></th>
<th><p><strong>McStas sample comp</strong></p>
<p><strong>+ author info in italic</strong></p></th>
<th><p><strong>Model</strong></p>
<p><strong>description</strong></p></th>
<th><p><strong>Main use</strong></p>
<p><strong>areas</strong></p></th>
<th><p><strong>Incoherent</strong></p>
<p><strong>scattering</strong></p></th>
<th><strong>Absorption</strong></th>
<th><p><strong>Bragg or other</strong></p>
<p><strong>elastic scattering</strong></p>
<p><strong>(type)</strong></p></th>
<th><p><strong>Inelastic scattering</strong></p>
<p><strong>(type)</strong></p></th>
<th><p><strong>Multiple</strong></p>
<p><strong>scattering</strong></p></th>
<th><p><strong>Non-trivial</strong></p>
<p><strong>sample geometry</strong></p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>1</td>
<td><p><a
href="http://www.mcstas.org/download/components/samples/Incoherent.html">Incoherent</a>
(Vanadium,</p>
<p>Plexiglass etc.)</p>
<p><a href="mailto:mcstas-users@mcstas.org"><em>McStas
team</em></a></p></td>
<td><p>Simple incoherent</p>
<p>scatterer</p></td>
<td>Generic, <a
href="https://confluence.esss.lu.se/display/DAM/McStas+sample+models+for+Imaging">imaging</a></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>2</td>
<td><p><a
href="http://www.mcstas.org/download/components/samples/Tunneling_sample.html">Tunelling_sample</a></p>
<p><em><a href="mailto:mcstas-users@mcstas.org">McStas team</a> / Kim
Lefmann</em></p></td>
<td><p>Idem 1, plus tunneling</p>
<p>peaks and QE broadening</p></td>
<td><p>Quasi-elastic</p>
<p>scattering,</p>
<p>backscattering</p></td>
<td></td>
<td></td>
<td></td>
<td><p>/</p>
<p>(Quasielastic</p>
<p>broadening + tunnel peaks)</p></td>
<td><p>( analytic</p>
<p>approach)</p></td>
<td></td>
</tr>
<tr class="odd">
<td>3</td>
<td><p><a
href="http://www.mcstas.org/download/components/samples/PowderN.html">PowderN</a></p>
<p><em><a href="mailto:mcstas-users@mcstas.org">McStas team</a> / <a
href="mailto:pkwi@fysik.dtu.dk">Peter Willendrup</a></em></p></td>
<td><p>Debye-scherrer cones,</p>
<p>tabular input (<a
href="https://github.com/McStasMcXtrace/McCode/wiki/Single-crystal---and-generating-its-input">lau</a>
/ laz)</p></td>
<td>Powder <a
href="https://confluence.esss.lu.se/display/DAM/McStas+sample+models+for+Diffraction">diffraction</a>,
<a
href="https://confluence.esss.lu.se/display/DAM/McStas+sample+models+for+Imaging">imaging</a> </td>
<td></td>
<td></td>
<td><p>(Debye-</p>
<p>Scherrer cones)</p></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>4</td>
<td><p><a
href="http://www.mcstas.org/download/components/contrib/Sample_nxs.html">Sample_nxs</a></p>
<p><a href="mailto:boin@helmholtz-berlin.de"><em>Mirko Boin,
HZB</em></a></p></td>
<td><p>Debye-scherrer cones,</p>
<p>unit-cell / atom input list</p></td>
<td>Powder <a
href="https://confluence.esss.lu.se/display/DAM/McStas+sample+models+for+Diffraction">diffraction</a>,
(future: <a
href="https://confluence.esss.lu.se/display/DAM/McStas+sample+models+for+Imaging">imaging</a>)</td>
<td></td>
<td></td>
<td><p>(Debye-</p>
<p>Scherrer cones)</p></td>
<td>/</td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>5</td>
<td><a
href="http://www.mcstas.org/download/components/samples/Single_crystal.html">Single_crystal</a><br />
<a href="mailto:mcstas-users@mcstas.org"><em>McStas team</em></a></td>
<td><p>Bragg spots,</p>
<p>tabular input (<a
href="https://github.com/McStasMcXtrace/McCode/wiki/Single-crystal---and-generating-its-input">lau</a>).
"Perfect imperfect"</p>
<p>single crystal with mosaicity / lattice</p>
<p>variation</p></td>
<td>Single crystal and MX <a
href="https://confluence.esss.lu.se/display/DAM/McStas+sample+models+for+Diffraction">diffraction</a></td>
<td></td>
<td></td>
<td>(Bragg spots)</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>6</td>
<td><p><a
href="http://www.mcstas.org/download/components/samples/Sans_spheres.html">Sans_spheres</a></p>
<p>(<a
href="http://www.mcstas.org/download/components/contrib/SANSCylinders.html">and
other similar</a>)<br />
<em><a href="mailto:mcstas-users@mcstas.org">McStas team</a>
and</em></p>
<p><a href="mailto:mcpe@nbi.dk"><em>Martin Cramer Pedersen,
KU</em></a></p></td>
<td><p>Hard spheres in thin solution and other</p>
<p>models, defined per-component...</p></td>
<td><a
href="https://confluence.esss.lu.se/display/DAM/McStas+sample+models+for+Large-scale+Structures">SANS</a></td>
<td></td>
<td></td>
<td>" " - SANS</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>7</td>
<td><p><a
href="http://www.mcstas.org/download/components/contrib/SANS_benchmark2.html">SANS_benchmark2</a>
(and a few</p>
<p>other stand-alone models)</p>
<p><a href="mailto:h.frielinghaus@fz-juelich.de"><em>Heinrich
Frielinghaus, FZJ/JCNS</em></a></p></td>
<td><p>Experimentally-benchmarked model</p>
<p>set for SANS</p></td>
<td><a
href="https://confluence.esss.lu.se/display/DAM/McStas+sample+models+for+Large-scale+Structures">SANS</a> </td>
<td></td>
<td></td>
<td>" " - SANS</td>
<td></td>
<td><p>up to</p>
<p>10 orders</p></td>
<td></td>
</tr>
<tr class="even">
<td>8</td>
<td><a
href="https://github.com/McStasMcXtrace/McCode/blob/master/mcstas-comps/samples/SasView_model.comp.Template">SASview_models</a> <br />
<a href="mailto:mcstas-users@mcstas.org"><em>McStas team</em></a></td>
<td>"Any" model from SASview / SASmodels</td>
<td><a
href="https://confluence.esss.lu.se/display/DAM/McStas+sample+models+for+Large-scale+Structures">SANS</a> </td>
<td></td>
<td></td>
<td>" " - SANS</td>
<td></td>
<td><p>at this</p>
<p>point</p></td>
<td></td>
</tr>
<tr class="odd">
<td>9</td>
<td><p><a
href="http://www.mcstas.org/download/components/contrib/Multilayer_Sample.html">Multilayer_sample</a></p>
<p><a href="mailto:robert.dalgliesh@stfc.ac.uk"><em>Rob Dalgliesh, ISIS
STFC</em></a></p></td>
<td>Multilayer-sample (additions of phase via matrix-formalism) with
incoherent background</td>
<td><a
href="https://confluence.esss.lu.se/display/DAM/McStas+sample+models+for+Large-scale+Structures">Reflectometry</a></td>
<td></td>
<td></td>
<td><p>" " - Reflectivity</p>
<p>curve</p></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>10</td>
<td><a
href="http://www.mcstas.org/download/components/samples/Phonon_simple.html">Phonon_simple</a><br />
<em><a href="mailto:mcstas-users@mcstas.org">McStas team</a> / <a
href="mailto:lefmann@nbi.dk">Kim Lefmann</a></em></td>
<td><p>Single-branch acoustic</p>
<p>phonon in FCC lattice</p></td>
<td><p>Inelastic scattering</p>
<p>phonons</p></td>
<td></td>
<td></td>
<td></td>
<td><p>(phonon, at this</p>
<p>point FCC lattice only)</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>11</td>
<td><p><a
href="http://www.mcstas.org/download/components/samples/Isotropic_Sqw.html">Isotropic_Sqw</a></p>
<p><em><a href="mailto:mcstas-users@mcstas.org">McStas team</a> / <a
href="mailto:farhi@ill.fr">Emmanuel Farhi</a></em></p></td>
<td><p>Structure and dynamics</p>
<p>in isotropic materials</p>
<p>(liquids, powders etc.)</p></td>
<td><p><a
href="https://confluence.esss.lu.se/display/DAM/McStas+sample+models+for+Spectroscopy">Inelastic
scattering</a>, <a
href="https://confluence.esss.lu.se/display/DAM/McStas+sample+models+for+Diffraction">diffraction</a>,</p>
<p>isotropic materials, <a
href="https://confluence.esss.lu.se/display/DAM/McStas+sample+models+for+Imaging">imaging</a> </p></td>
<td></td>
<td></td>
<td><p>(Debye-</p>
<p>Scherrer cones)</p></td>
<td><p>isotropic inelastic</p>
<p>scattering</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>12</td>
<td><a
href="http://www.mcstas.org/download/components/samples/Res_sample.html">Res_sample</a><br />
<a href="mailto:mcstas-users@mcstas.org"><em>McStas team</em></a></td>
<td><p>Resolution-oriented</p>
<p>sample component</p></td>
<td>Generic</td>
<td>" "</td>
<td></td>
<td></td>
<td><p>" " flat, isotropic inelastic</p>
<p>scattering</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>13</td>
<td><a
href="http://www.mcstas.org/download/components/samples/TOFRes_sample.html">TOFRes_sample</a><br />
<em><a href="mailto:mcstas-users@mcstas.org">McStas team</a> / <a
href="mailto:lefmann@nbi.dk">Kim Lefmann</a></em></td>
<td><p>Idem Res_sample, with TOF</p>
<p>support</p></td>
<td>Generic</td>
<td>" "</td>
<td></td>
<td></td>
<td><p>" " flat, isotropic inelastic</p>
<p>scattering</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>14</td>
<td><p><a
href="https://github.com/McStasMcXtrace/McCode/blob/master/mcstas-comps/contrib/Spot_sample.comp">Spot_sample</a></p>
<p><em><a href="mailto:granrothge@ornl.gov">Garrett Granroth</a>,
SNS/ORNL</em></p></td>
<td><p>Resolution-oriented</p>
<p>sample component</p>
<p>Dirac delta-functions in (Q and energy)</p></td>
<td><a
href="https://confluence.esss.lu.se/display/DAM/McStas+sample+models+for+Spectroscopy">Inelastic
scattering</a></td>
<td></td>
<td></td>
<td>" "</td>
<td>" "</td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>15</td>
<td><p><a
href="https://github.com/McStasMcXtrace/McCode/tree/master/mcstas-comps/contrib/union">Union
components</a>,</p>
<p><a href="mailto:mads.bertelsen@esss.se">Mads Bertelsen,
ESS</a></p></td>
<td>A set of components that allows to build a complex sample/sample
environment from basic geometries and physics/material properties</td>
<td>Generic</td>
<td></td>
<td></td>
<td>Single crystalline or Powder crystalline</td>
<td>( - single acoustic phonon being included 2018)</td>
<td></td>
<td>( - if built from cylinders, spheres, boxes, ...)</td>
</tr>
<tr class="even">
<td>16</td>
<td><p><a
href="https://github.com/McStasMcXtrace/McCode/blob/master/mcstas-comps/contrib/Single_crystal_inelastic.comp">Single_crystal_inelastic</a></p>
<p><a href="mailto:duc.le@stfc.ac.uk">Duc Le, ISIS STFC</a></p></td>
<td>4D-equivalent of Isotropic_Sqw / Single_crystal</td>
<td><p><a
href="https://confluence.esss.lu.se/display/DAM/McStas+sample+models+for+Diffraction">Elastic</a>
and <a
href="https://confluence.esss.lu.se/display/DAM/McStas+sample+models+for+Spectroscopy">inelastic</a></p>
<p>experiments with</p>
<p>crystals</p></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>?¿?</td>
</tr>
<tr class="odd">
<td>17</td>
<td><a
href="https://github.com/McStasMcXtrace/McCode/blob/master/mcstas-comps/samples/Magnon_bcc.comp">Magnon_bcc</a><br />
<em><a href="mailto:mcstas-users@mcstas.org">McStas team</a> / <a
href="mailto:lefmann@nbi.dk">Kim Lefmann</a></em></td>
<td>FM / AFM magnon in BCC lattice</td>
<td>Inelastic scattering magnon</td>
<td></td>
<td></td>
<td></td>
<td><p>(magnon, at this</p>
<p>point BCC lattice only)</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>18</td>
<td><a
href="https://github.com/mctools/ncrystal/blob/master/ncrystal_mcstas/NCrystal_sample.comp">NCrystal_sample</a><br />
<a href="mailto:xcai@dtu.dk">Xiao Xiao Cai, DTU Nutech/ESS</a></td>
<td>Single crystal and powder diffraction, with isotropic inelastic
scattering</td>
<td>Powder and Single_crystal <a
href="https://confluence.esss.lu.se/display/DAM/McStas+sample+models+for+Diffraction">diffraction</a>,
<a
href="https://confluence.esss.lu.se/display/DAM/McStas+sample+models+for+Imaging">imaging</a> </td>
<td></td>
<td></td>
<td></td>
<td>(in an isotropic form)</td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>19</td>
<td><p><strong>Below this line not yet</strong></p>
<p><strong>available in repo</strong></p></td>
<td><p><strong>Below this line not yet</strong></p>
<p><strong>available in repo</strong></p></td>
<td><p><strong>Below this line not yet</strong></p>
<p><strong>available in repo</strong></p></td>
<td><p><strong>Below this line not yet</strong></p>
<p><strong>available in repo</strong></p></td>
<td><p><strong>Below this line not yet</strong></p>
<p><strong>available in repo</strong></p></td>
<td><p><strong>Below this line not yet</strong></p>
<p><strong>available in repo</strong></p></td>
<td><p><strong>Below this line not yet</strong></p>
<p><strong>available in repo</strong></p></td>
<td><p><strong>Below this line not yet</strong></p>
<p><strong>available in repo</strong></p></td>
<td><p><strong>Below this line not yet</strong></p>
<p><strong>available in repo</strong></p></td>
</tr>
<tr class="even">
<td>20</td>
<td><p>"Polycrystal"</p>
<p><em><a href="mailto:alcer@fysik.dtu.dk">Alberto Cereser</a> + <a
href="mailto:erkn@fysik.dtu.dk">Erik Knudsen</a>, DTU
Physics</em></p></td>
<td><p>Engineering-diffraction / imaging oriented</p>
<p>multigrain sample</p></td>
<td>Engineering-<a
href="https://confluence.esss.lu.se/display/DAM/McStas+sample+models+for+Diffraction">diffraction</a>
/ <a
href="https://confluence.esss.lu.se/display/DAM/McStas+sample+models+for+Imaging">imaging</a> </td>
<td></td>
<td></td>
<td>(Bragg spots)</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>21</td>
<td><p>"Magnetic single crystal"</p>
<p><em><a href="mailto:udby@nbi.dk">Linda Udby</a> KU, + <a
href="mailto:erkn@fysik.dtu.dk">Erik Knudsen</a>, DTU</em></p></td>
<td><p>Bragg spots from lattice ala Single_crystal</p>
<p>plus magnetic lattice. Tabular input (<a
href="https://github.com/McStasMcXtrace/McCode/wiki/Single-crystal---and-generating-its-input">lau</a>)</p></td>
<td>Single crystal magnetic <a
href="https://confluence.esss.lu.se/display/DAM/McStas+sample+models+for+Diffraction">diffraction</a></td>
<td></td>
<td></td>
<td>(Bragg spots)</td>
<td></td>
<td></td>
<td>/ ?¿?</td>
</tr>
<tr class="even">
<td>22</td>
<td>"Specular reflectometry"</td>
<td>Use a reflectivity-curve with e.g. Mirror.comp</td>
<td><a
href="https://confluence.esss.lu.se/display/DAM/McStas+sample+models+for+Large-scale+Structures">Reflectometry</a>  </td>
<td></td>
<td></td>
<td><p>" " - Reflectivity</p>
<p>curve</p></td>
<td></td>
<td></td>
<td></td>
</tr>
</tbody>
</small>
</table>

