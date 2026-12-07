---
layout: single
title: "Structural tools"
permalink: /critic2/manual/structure/
excerpt: "Structural tools for crystallographic computations in critic2."
sidebar:
  - repo: "critic2"
    nav: "critic2_manual"
toc: true
toc_label: "Structural tools"
toc_sticky: true
---

## Relabel the Atoms in the Structure (ATOMLABEL) {#c2-atomlabel}

The ATOMLABEL keyword can be used to change the atomic labels for the
atoms in the current structure:
~~~
ATOMLABEL template.s
~~~
The template string (`template.s`) is used to build the new atomic
names. The format specifiers for this template are:

* `%aid`: the index for the atom in the non-equivalent atom list.

* `%id`: the index for the atom in the non-equivalent atom list,
   counting only the atoms of the same type.

* `%S`: the atomic symbol, derived from the current atomic number.

* `%s`: same as `%S`, but lowercase.

* `%l`: the current atom label.

## Powder Diffraction (POWDER) {#c2-powder}

The keyword POWDER calculates the powder diffraction pattern for the
current crystal structure:
~~~
POWDER [TH2INI t2i.r] [TH2END t2e.r] [{L|LAMBDA} l.r]
       [FPOL fpol.r] [NPTS npts.i] [SIGMA sigma.r]
       [ROOT root.s] [HARD|SOFT] [PEAKS file.s]
~~~
Only the $$2\theta$$ range from `t2i.r` (default: 5 degrees) to
`t2e.r` (default: 90 degrees) will be plotted. The wavelength of the
incident radiation is given by `l.r` (in angstrom, default: 1.5406
angstrom, corresponding to Cu-K&alpha;). The polarization of the X-ray
radiation affects the treatment of the resulting intensities. The
default is `fpol.r = 0`, unpolarized light. For synchrotron radiation,
use `fpol.r = 0.95`. `npts.i` is the number of points in the generated
spectrum (default: 10001). Gaussian broadening is used on the observed
peaks, with width parameter `sigma.r` (default: 0.05 degrees).

By default, two files are generated: `<root>_xrd.dat`, containing the
$$2\theta$$ versus intensity data, and `<root>_xrd.gnu`, the gnuplot
script to plot it. The name of these files can be changed using the
[ROOT](/critic2/manual/misc/#c2-root) keyword. The Miller indices of
the peaks are written to the standard output.

If the PEAKS keyword is used, the list of reflections in the
$$2\theta$$ range (angle and intensity) is written to `file.s`, in
the format used by [COMPARE](#c2-compare) and
[COMPAREVC](#c2-comparevc) (the extension must be `.peaks` to use it
with those keywords). The file also contains the $$2\theta$$ range,
the wavelength, and the polarization used.

The `HARD` and `SOFT` keywords control how peaks right outside the
plot range are treated. In a `HARD` powder diffraction pattern, the
peaks outside the plot range are not computed, and therefore their
tails will not appear on the plot even if the corresponding peak is so
close that the contribution to the RDF would be significant. In a
`SOFT` powder diffraction pattern, all peaks are computed and
represented, even if the maximum is outside the plot range. Default:
`SOFT`.

## Radial Distribution Function (RDF) {#c2-rdf}

The RDF keyword calculates the radial distribution function (RDF) for
the current crystal or molecular structure:
~~~
RDF [RINI t2i.r] [REND t2e.r] [SIGMA sigma.r] [NPTS npts.i]
    [ROOT root.s] [PAIR is1.s is2.s [PAIR is1.s is2.s ...]]
    [HARD|SOFT]
~~~
The definition of RDF is similar to the one found in
[Willighagen et al., Acta Cryst. B 61 (2005) 29](https://doi.org/10.1107/S0108768104028344),
but where the atomic charges are replaced by the square root of the
atomic number. Each pair of atoms A and B at a distance $$d_{AB}$$ in
the system will create a peak in the RDF with a Gaussian shape:
\begin{equation}
I_{AB}(r) = \sqrt{Z_AZ_B}\times \exp\left(-\frac{(r-d_{AB})^2}{2\sigma^2}\right)
\end{equation}
The RDF is constructed from the sum of all $$I_{AB}(r)$$ functions from all
unique atom pairs by doing:
\begin{equation}
{\rm RDF}(r) = \sum_{A<B} \frac{I_{AB}(r)}{r^2N_{\rm cell}}
\end{equation}
where $$N_{\rm cell}$$ is the number of atoms in the unit cell. Each
pair of atoms counts once, so the RDF does not depend on the symmetry
of the crystal. In a molecule, the sum of the $$I_{AB}(r)$$ is not
divided by $$r^2N_{\rm cell}$$.

The RDF is plotted from an initial distance `t21.r` (default: 0) up to
a maximum distance `t2e.r` (default: 25 bohr) using `npts.i` points in
that interval (default: 10001). Gaussian broadening is used with sigma
equal to `sigma.r` (default: 0.05 bohr). The default units of `RINI`,
`REND`, and `SIGMA` are bohr in crystals and angstrom in molecules
(this can be changed with the
[UNITS](/critic2/manual/inputoutput/#c2-units) keyword).

Two files are generated: `<root>_rdf.dat`, containing the RDF versus
distance data, and `<root>_rdf.gnu`, the gnuplot script to plot
it. The name of these files can be changed using the
[ROOT](/critic2/manual/misc/#c2-root) keyword. If
`PAIR` is given, only the distances between atoms of type `is1.s` and
`is2.s` will contribute to the RDF. Multiple `PAIR` keywords can be
used. The `is1.s` and `is2.s` must be the name of an atomic species in
the system.

The `HARD` and `SOFT` keywords control how peaks right outside the
plot range are treated. In a `HARD` RDF, the peaks outside the plot
range are not computed, and therefore their tails will not appear on
the plot even if the corresponding peak is so close that the
contribution to the RDF would be significant. In a `SOFT` RDF, all
peaks are computed and represented, even if the maximum is outside the
plot range. Default: `SOFT`.

## Average Minimum Distances (AMD) {#c2-amd}

The AMD keyword calculates the average minimum distances
vector. Element i in this vector corresponds to the average of all the
i-th nearest-neighbor distances in the crystal or molecule. The AMD
has been proposed as a way to compare crystal structures in
[Widdowson et al., Match. Commun. Math. Comput. Chem., 87 (2022) 529](http://dx.doi.org/10.46793/match.87-3.529W).
~~~
AMD [nnmax.i]
~~~
The AMD is calculate up to a maximum number of nearest-neighbors equal
to `nnmax.i` (default: 100). In a molecule, `nnmax.i` is capped at the
number of atoms in the molecule minus one.

## Compare Crystal and Molecular Structures (COMPARE) {#c2-compare}

The COMPARE keyword compares two or more structures:
~~~
COMPARE {.|file1.s} {.|file2.s} [{.|file3.s} ...]
COMPARE ... [MOLECULE|CRYSTAL]
COMPARE ... [REDUCE eps.r] [NOH]
COMPARE ... [GPWDF|POWDER|RDF|AMD|EMD] [TH2INI t2i.r] [XEND xend.r]
            [LAMBDA l.r] [FPOL fpol.r] [SIGMA sigma.r] [ALPHA alpha.r]
            [NORM 1|2|INF] ## crystals
COMPARE ... [SORTED|RDF|ULLMANN|UMEYAMA]  ## molecules
~~~
At least two structures are required for the comparison.  The
structures can be given as external files (`file1.s`,
`file2.s`,...). The behavior regarding the input format is the same as
in CRYSTAL and MOLECULE: the file format is identified using the file
extension or its contents if the extension is not enough. If a dot
(".") is used instead of a file name, the current structure
(previously loaded with CRYSTAL/MOLECULE) is used; it is an error if
there is none. A file with extension `.peaks` can also be given to
provide powder diffraction peak information directly (see below).

There are two distinct modes of operation in COMPARE, depending on
whether a molecular or crystal comparison is carried out. If the
structures are all molecules or if the MOLECULE keyword is used, then
the structures are compared as molecules. If any one of the structures
is a crystal or if the CRYSTAL keyword is used, a crystal comparison
is done.

If the NOH keyword is used, either with molecules or crystals, the
hydrogen atoms are stripped from the structures before running the
comparison.

If more than two structures are used in COMPARE, critic2 will compare
each pair of structures and present the resulting similarity
matrix. Alternatively, if the REDUCE keyword is used, a threshold
(`eps.r`) is applied to determine whether two structures are equal or
not. Critic2 then prints the similarity matrix of the unique
structures only (the pairs with a repeated structure are not
compared), followed by a list of unique structures and repeated
structures. The threshold has the same units as the
differences in the output; in particular, in the molecular comparison
it has the units of the RMS (angstrom by default, see the
[UNITS](/critic2/manual/inputoutput/#c2-units) keyword).

The COMPARE keyword does not require a previous CRYSTAL or MOLECULE
keyword. Hence, valid critic2 inputs would be:
~~~
COMPARE bleh1.scf.in bleh2.cif
COMPARE bleh1.xyz bleh2.wfx
~~~
provided the files exist.

Examples of how to carry out structure comparisons in crystals and
molecules are given in the
[corresponding example](/critic2/examples/example_13_01_strcompare/).

### Crystal Comparison

There are several ways of comparing crystals:

- `GPWDF`: compare powder diffraction patterns between crystals or
  between a crystal and an experimental patterns using Gaussian
  cross-correlation functions [A. Otero-de-la-Roza, J. Appl. Cryst. 57 (2024) 1401-1414](https://doi.org/10.1107/S1600576724007489).
  See also the [POWDER](/critic2/manual/structure/#c2-powder) keyword.
  This is the default if no method is given.

- `POWDER`: compare powder diffraction patterns using a triangle
  function (de Gelder's method) [de Gelder et al., J. Comput. Chem., 22 (2001) 273](https://doi.org/10.1002/1096-987X(200102)22:3%3C273::AID-JCC1001%3E3.0.CO;2-0).
  See also the [POWDER](/critic2/manual/structure/#c2-powder) keyword.

- `RDF`: compare radial distribution functions ([RDF](/critic2/manual/structure/#c2-rdf) keyword).

- `AMD`: compare using average minimum distances ([AMD](/critic2/manual/structure/#c2-amd) keyword),
  [Widdowson et al., Match. Commun. Math. Comput. Chem., 87 (2022) 529](https://doi.org/10.46793/match.87-3.529W).

- `EMD`: powder diffraction patterns compared with the earth mover's distance (EMD),
  [Rubner et al., Int. J. Comput. Vis. 40.2 (2000) 99-121](https://doi.org/10.1023/A:1026543900054).

The default is GPWDF. In all cases, COMPARE finds the measure of
similarity (DIFF) based on the corresponding functions (RDF,
diffractogram, AMD, etc.). Two crystal structures are exactly equal if
`DIFF = 0`. Maximum dissimilarity occurs when `DIFF = 1`.

In the case of RDF and POWDER, the crystal similarity measure is
calculated using the cross-correlation functions defined in
[de Gelder et al., J. Comput. Chem., 22 (2001) 273](https://doi.org/10.1002/1096-987X(200102)22:3%3C273::AID-JCC1001%3E3.0.CO;2-0).
with the triangle weight. In AMD, the dissimilarity is calculated by
default as the infinite-norm of the two AMD vectors (the maximum of
the absolute values of the differences). This can be change to the
1-norm (the sum of the absolute values) or the 2-norm (the Euclidean
distance) using the NORM keyword. The AMD dissimilarity is in atomic
units (bohr). In EMD, discrete powder diffraction patterns are
compared using the earth mover's distance. The intensities of each
pattern, calculated or read from a peaks file, are normalized to a
sum of one, so the result does not depend on their scale.

Powder diffraction patterns for GPWDF, POWDER and EMD are calculated
from `t2i.r` (TH2INI keyword, default: 5) up to `xend.r` (XEND
keyword, default: 50), with wavelength `l.r` in angstrom (LAMBDA
keyword, default: 1.5406, Cu K-$$\alpha$$) and polarization `fpol.r`
(FPOL keyword; 0 = unpolarized, the default, 0.95 = synchrotron). Radial distribution
functions are calculated from zero up to `xend.r` bohr (XEND keyword,
default: 25 bohr). SIGMA is the Gaussian broadening parameter for the
powder diffraction (default: 0.05 degrees) or RDF peaks (it must be
positive in RDF). ALPHA is the width of the triangle in the Gaussian
cross-correlation function used by GPWDF (default: 0.5 degrees). AMD vectors are calculated up to a
maximum of 100 nearest neighbors.

If LAMBDA is used, the angles in the `.peaks` files (see below) are
understood to be measured with that wavelength, and TH2INI and XEND
are angles at that wavelength. The default $$2\theta$$ range is the
one that contains the same reflections as the 5 to 50 degrees range
with Cu K-$$\alpha$$ (for instance, 0.52 to 5.08 degrees if LAMBDA is
0.1617). If any of the patterns is a `.peaks` file, the wavelength,
the polarization and the $$2\theta$$ range can be taken from the file
(see below). The powder patterns are always compared at constant
interplanar distance: before the comparison, the reflection angles
are converted to the angles of the same reflections with Cu
K-$$\alpha$$ radiation. Therefore, SIGMA and ALPHA are always given
in degrees of $$2\theta$$ for Cu K-$$\alpha$$, they have the same
meaning for any wavelength, and the DIFF calculated with different
wavelengths are comparable (they differ only by the effect of the
Lorentz-polarization factor on the intensities). The reflections that
cannot be observed with Cu K-$$\alpha$$ radiation (interplanar
distance below 0.7703 angstrom) are not compared: XEND is reduced if
necessary, and the peaks in a `.peaks` file beyond that limit are
discarded.

If a file with extension `.peaks` is given and the GPWDF, POWDER, or
EMD crystal comparisons are used, read the diffraction peak info from
the file. The file must give one peak per line in the format:
~~~
2*theta Intensity
~~~
where $$2\theta$$ is given in degrees and the intensity corresponds to
the peak area. The powder diffraction pattern for the POWDER
comparison is synthesized from this information by placing Gaussian
functions at the peak positions with the same parameters as for the
other structures.

A `.peaks` file can also contain lines that give the $$2\theta$$
range covered by the pattern, and the wavelength (in angstrom) and
polarization of the radiation used to measure it:
~~~
@th2ini 1.0
@th2end 6.0
@lambda 0.1617
@fpol 0.95
~~~
The two limits of the range must be given together. The files written
by [XRPD](#c2-xrpd) and by the PEAKS option of [POWDER](#c2-powder)
contain this information. It is used as follows:

- The $$2\theta$$ range of the comparison is, in order of preference:
  the TH2INI and XEND keywords; the range in the `.peaks` files (if
  there are several, the range common to all of them); the default
  range if there are no `.peaks` files. If a `.peaks` file does not
  give its range, it goes from its first to its last peak, with a
  margin of 0.5 degrees of $$2\theta$$ for Cu K-$$\alpha$$ on each
  side. The peaks
  in the files that are outside the range are not used in the
  comparison, and their number is written to the output.

- The wavelength and polarization for the calculated patterns are, in
  order of preference: the LAMBDA and FPOL keywords; the values in
  the `.peaks` files, if all of them have the same; the default
  values.

- If LAMBDA is used, the angles in all the `.peaks` files are
  understood to be at that wavelength, whatever the files say.
  Otherwise, the angles in each file are at the wavelength given in
  the file; a file that does not give its wavelength is understood to
  be at the wavelength of the calculated patterns (the value used is
  written to the output). Since the patterns are compared at constant interplanar
  distance, lists of peaks measured with different wavelengths can be
  compared with each other.

### Molecular Comparison

For the molecular comparison, there are several options. If the SORTED
keyword is used, the atomic sequence in each molecule is assumed to be
the same. In this case, COMPARE finds the translation and rotation
that brings the molecules into closest agreement with each other and
reports the resulting root-mean-square (RMS) of the atomic positions.
The molecular rotation is calculated using Walker et al.'s quaternion
algorithm
([Walker et al., CVGIP-Imag. Understan. 54 (1991) 358](https://doi.org/10.1016/1049-9660(91)90036-O)).
For the comparison to work correctly, it is necessary that the two
molecules have the same number of atoms and that the atoms are in the
same sequence. If the atoms in the same position of the two sequences
are not of the same element, the molecules cannot be matched.

If the molecules have the same atomic connectivity (the same molecular
diagram) but the atomic sequences are not equivalent, i.e. the atoms
are disordered, then the ULLMANN or UMEYAMA methods can be used.  The
Umeyama approach (keyword: UMEYAMA) uses a weighted graph
matching method based on the algorithm proposed in
[Umeyama, S., IEEE PAMI, 10 (1988) 695-703](http://dx.doi.org/10.1109/34.6778).
Umeyama's method is non-iterative, but approximate. It pairs atoms of
the same element, but if there are significant differences between
the structures being compared, or if they are highly symmetric,
UMEYAMA may find the wrong atomic permutation, so it is a good idea
to always check that the RMS in the output is reasonable.  The Ullmann
approach (keyword: ULLMANN) uses a
modified version of Ullmann's subgraph matching algorithm
([Ullmann, J. R., J. ACM 23 (1976) 31-42](https://doi.org/10.1145/321921.321925)).
This method finds all possible matching sequences based on graph
connectivity alone, then selects the sequence with lowest RMS upon
molecular rotation. Atoms with a single bond (hydrogens, halogens,...)
are not permuted in this search: once the rest of the molecule is
matched, each of them is paired with the closest atom of the same
element bonded to the matching atom. This keeps the method fast for
molecules with methyl or tert-butyl groups, although the lowest RMS is
not guaranteed for very different conformations. ULLMANN is more
reliable than UMEYAMA but may become expensive for large molecules
with a very symmetric skeleton. If the connectivities of the two
molecules are different, no matching sequence is found.

When the atoms of two molecules cannot be matched, the output shows
"no match" instead of the RMS.

The ULLMANN method is the default if the number and types of atoms in
the molecules being compared are the same. If this is not the case, or
if the RDF keyword is used, then radial distribution functions are
employed and the comparison is similar to how RDF works in crystals.

## Compare Crystal Structures Allowing Cell Deformations (COMPAREVC) {#c2-comparevc}

The COMPAREVC keyword (variable-cell compare) is used to compare two
crystal structures, or a crystal structure and an experimental powder
diffraction pattern, allowing one of structures to have its lattice
deformed to match the other structure. Considering deformations of one
of the structures is useful when comparing crystals that have similar
motifs but slightly mismatched lattices as a result of, for instance,
deformations caused by temperature, pressure, errors arising from
approximations in computational methods, experimental uncertainties
and other factors.

There are two methods implemented in COMPAREVC: VCGPWDF (default) and
VCPWDF. The keyword that chooses the method, if given, goes right after
COMPAREVC, before the structures. The syntax of COMPAREVC is:
~~~
COMPAREVC [VCGPWDF] {.|file1.s} {.|file2.s} [SP|LOCAL|GLOBAL] [SAFE|QUICK] [ALPHA alpha.r]
          [SIGMA sigma.r] [LAMBDA lambda.r] [FPOL fpol.r] [TH2INI t2i.r] [TH2END t2e.r]
          [WRITE file.s] [MAXFEVAL maxfeval.i] [BESTEPS besteps.r]
          [MAXELONG maxelong.r] [MAXANG maxang.r]
COMPAREVC VCPWDF {.|file1.s} {.|file2.s} [THR thr.r] [WRITE file.s] [NOH] [MAXELONG me.r]
          [MAXANG ma.r] [MAXVOL mv.r]
~~~

### Default behavior of COMPAREVC

The default syntax for COMPAREVC is:
~~~
COMPAREVC [VCGPWDF] {.|file1.s} {.|file2.s} [SP|LOCAL|GLOBAL] [SAFE|QUICK] [ALPHA alpha.r]
          [SIGMA sigma.r] [LAMBDA lambda.r] [FPOL fpol.r] [TH2INI t2i.r] [TH2END t2e.r]
          [WRITE file.s] [MAXFEVAL maxfeval.i] [BESTEPS besteps.r]
          [MAXELONG maxelong.r] [MAXANG maxang.r]
~~~
which implements the VCGPWDF variant of the approach.
Using this method requires compiling critic2 with the
[NLOPT library](/critic2/installation/#c2-nlopt). If NLOPT is not
available, the VCPWDF version of COMPAREVC is used instead (see
below), and the options that only exist in the default version (SP,
LOCAL, ALPHA, LAMBDA,...) give an error.

This version of COMPAREVC is described in
[A. Otero-de-la-Roza, J. Appl. Cryst. 57 (2024) 1401-1414](https://doi.org/10.1107/S1600576724007489).
This method is used to compare: a) two crystal structures, or b) a
crystal structure and an X-ray powder diffraction pattern, in both
cases allowing for cell deformations of one of the structures
to account for temperature, pressure, and other effects that cause
cell deformations.

The two structures being compared are represented by their diffraction
patterns, as a list of pairs of reflection angles and intensities
$$(\theta,I)$$. The first diffraction pattern is calculated from the crystal
structure in `file1.s`. The second diffraction pattern is derived from
`file2.s`. If `file2.s` is a crystal structure, the $$(\theta,I)$$ are
calculated in the same way as for the first structure. Alternatively,
`file2.s` can be a file containing a list of diffraction peaks
(with extension `.peaks`), generated by fitting an experimental
patttern using the [XRPD](#c2-xrpd) keyword. The `.peaks` file can
contain the $$2\theta$$ range of the pattern and the wavelength and
polarization of the radiation (see the description of the format in
[COMPARE](#c2-compare)).
The behavior regarding the input format is the same as in CRYSTAL: the
file format is identified using the file extension or its contents if
the extension is not enough. If a dot (".") is used instead of a file
name, the current structure (previously loaded with CRYSTAL) is used.

COMPAREVC carries out a global search over all possible deformations
of the lattice from crystal structure 1 within a certain range of cell
elongations (given by `maxelong.r`) and changes in cell angle
(`maxang.r`), looking for the best possible agreement with structure 2.
At each lattice deformation, the GPWDF similarity score
between the powder diffraction patterns of structures 1 and 2 is
calculated (see the [COMPARE](#c2-compare) keyword), and then
minimized. The lowest GPWDF value found from this global search,
corresponding to the deformation of structure 1 that best matches
structure 2, is the final COMPAREVC similarity score.

The meaning of the different options is as follows:

- `GLOBAL`: carry out a global search over deformations of structure 1
followed by local GPWDF minimizations, as described above. This is the
default.

- `LOCAL`: minimize GPWDF as a function of lattice deformations of
structure 1, starting only at the provided structure. This is the
local minimization equivalent of the global minimization in `GLOBAL`.

- `SP`: calculate the GPDWF index at the original structure and do not
carry out any minimization. This is equivalent to the
[COMPARE](#c2-compare) keyword with the GPWDF option.

- `ALPHA`: width of the triangle in the Gaussian version of de
Gelder's cross-correlation function, in degrees of $$2\theta$$ for Cu
K-$$\alpha$$ radiation (default: 0.5).

- `SIGMA`: Gaussian broadening parameter of the peaks, in degrees of
$$2\theta$$ for Cu K-$$\alpha$$ radiation (default: 0.05).

- `MAXFEVAL`: the global search is considered to be converged if
`MAXFEVAL` evaluations of the GPWDF index have been calculated with
no decrease in value. Default: 5000.

- `BESTEPS`: the function evaluation counter is reset every time a
GPWDF score lower than the current lowest value is found. If the
difference between the current GPWDF and the lowest GPWDF known is
lower than `BESTEPS`, do not reset the counter. A higher `BESTEPS`
makes the convergence faster but may give an inaccurate COMPAREVC
score. Default: 1e-3.

- `MAXELONG`: maximum percent change in cell lengths for structure 1
deformations. Default: 0.10 (10%).

- `MAXANG`: maximum cell angle deformations allowed for
structure 1. Default: 5 degrees.

- `QUICK`: use the quick settings for the global search:
`BESTEPS` is 1e-3, `MAXFEVAL` is 5000, `MAXELONG` is 0.10, and
`MAXANG` is 5. This is the default.

- `SAFE`: use the safe settings for the global search:
`BESTEPS` is 1e-4, `MAXFEVAL` is 10000, `MAXELONG` is 0.15, and
`MAXANG` is 10.

- `LAMBDA`: wavelength for the X-ray diffraction patterns calculated
from structures. If structure 2 is a `.peaks` file, this must be the
wavelength with which the pattern was measured. Default: the
wavelength in the `.peaks` file, if it has one; otherwise, 1.5406
angstrom (Cu K-$$\alpha$$). The patterns are compared at constant
interplanar distance: the reflection angles are converted to the
angles of the same reflections with Cu K-$$\alpha$$ radiation before
the comparison, so `ALPHA` and `SIGMA` have the same meaning and the
similarity scores are comparable for any wavelength. The width of the
comparison function at the given wavelength is written to the output.
The peaks that cannot be observed with Cu K-$$\alpha$$ radiation
(interplanar distance below 0.7703 angstrom) are not compared.

- `FPOL`: polarization of the radiation used in the Lorentz-polarization
correction of the calculated intensities (0 = unpolarized, 0.95 =
synchrotron). Default: the value in the `.peaks` file, if it has one;
otherwise, 0.

- `TH2INI`, `TH2END`: $$2\theta$$ range of the comparison, in degrees
at the wavelength of the patterns. Default: the range in the `.peaks`
file or, if it does not have one, from its first to its last peak
with a margin of 0.5 degrees (for Cu K-$$\alpha$$) on each side. If
structure 2 is a crystal, the range that contains the same reflections
as 5 to 50 degrees with Cu K-$$\alpha$$ radiation. The peaks in the
`.peaks` file outside the range are not compared. In every step of
the search, the reflections of structure 1 that are inside the range
for the current cell are used.

- `WRITE`: write the deformed structure 1 that best matches structure
2 in `file.s` (the format is guessed from the extension). Also, write
the calculated diffraction pattern for the final structure in
`<root>-final.xy`. You can change the root of the file with the
[ROOT](/critic2/manual/misc/#c2-root) keyword. WRITE is ignored with
`SP`, since the cell is not changed.

### The VCPWDF method

~~~
COMPAREVC VCPWDF {.|file1.s} {.|file2.s} [THR thr.r] [WRITE file.s] [NOH] [MAXELONG me.r]
          [MAXANG ma.r] [MAXVOL mv.r]
~~~

The COMPAREVC/VCPWDF method works by exploring the set of lattice
basis changes that transform the reduced cell of the first crystal
into the reduced cell of the second crystal. For each transformation,
the cell parameters are then forced to be equal, and the similarity is
calculated using de Gelder's method (the POWDIFF option in
the [COMPARE](#c2-compare) keyword). The lowest POWDIFF found in this
way is the calculated variable-cell similarity measure
(VC-POWDIFF). The algorithm is described in detail in
[Mayo et al., CrystEngComm (2022)](https://doi.org/10.1039/D2CE01080A).
This keyword corresponds to the VC-PWDF (variable-cell POWDIFF)
described in the article.

The structures contained in `file1.s` and `file2.s` are compared using
the variable-cell comparison algorithm. The behavior regarding the
input format is the same as in CRYSTAL and MOLECULE: the file format
is identified using the file extension or its contents if the
extension is not enough. If a dot (".") is used instead of a file
name, the current structure (previously loaded with CRYSTAL/MOLECULE)
is used.

There are several optional keyword to COMPAREVC/VCPWDF. If THR is
given, stop the comparison if the calculated similarity measure
(VC-POWDIFF) is lower than thr.r. This is useful for speeding up
calculations in which we set a threshold below which we accept two
crystal structures are equal. If WRITE, write the transformed
structure to file `file.s` (the format is guessed from the
extension). If NOH, remove the hydrogens from both structures before
comparing. The MAXELONG, MAXANG, and MAXVOL options control the
maximum elongation, maximum angle change, and maximum volume change
allowed for the cell deformation. By default, they are 30% (0.3), 20
degrees, and 50% (0.5) respectively.

## Transform the Unit Cell (NEWCELL) {#c2-newcell}

The NEWCELL keyword transforms the unit cell used to describe the
current crystal structure to a new cell:
~~~
NEWCELL {x1.r y1.r z1.r x2.r y2.r z2.r x3.r y3.r z3.r|n1.i n2.i n3.i} [INV|INVERSE]
        [ORIGIN {x0.r y0.r z0.r|ATOM id.i|INVERSION}]
NEWCELL [{PRIMSTD|STANDARD|PRIMITIVE} [REFINE]]
NEWCELL [NIGGLI|DELAUNAY]
NEWCELL ORIENT {HKL h.i k.i l.i|UVW u.i v.i w.i} [A|B|C] [PRIMITIVE]
        [ORIGIN {x0.r y0.r z0.r|ATOM id.i|INVERSION}]
NEWCELL ORIGIN {x0.r y0.r z0.r|ATOM id.i|CM|CENTER|INVERSION}
NEWCELL NICE [inice.i] [MINDISP]
NEWCELL REACH [ireach.i] [MINDISP]
~~~
The new unit cell is given by the vectors (`x1.r` `y1.r` `z1.r`),
(`x2.r` `y2.r` `z2.r`), and (`x3.r` `y3.r` `z3.r`) in
crystallographic coordinates relative to the old unit cell. The x1,
x2, x3 vectors must be pure translations of the old cell; either
lattice vectors, centering vectors, or combinations of the
two. Alternatively, if three integers are given (`n1.i` `n2.i` `n3.i`),
NEWCELL builds a supercell with `n1.i` cells in the a direction,
`n2.i` cells in the b direction, and `n3.i` cells in the c direction.

NEWCELL unloads all fields (except the promolecular density) and
clears the critical point list. If the INV (or INVERSE) keyword is
used, the input vectors correspond to the crystallographic coordinates
of the old cell in the new coordinate system. A NEWCELL transformation
is the inverse of the same transformation using the INV keyword.
Optionally, if an ORIGIN vector is given, (`x0.r` `y0.r` `z0.r`), the
cell origin is translated to x0. The units of x0 are crystallographic
coordinates of the original cell. Instead of the vector, the new
origin can be one of:

* `ATOM id.i`: the atom with complete-list ID `id.i`.

* `CM`: the center of mass of the atoms in the cell.

* `CENTER`: the point that puts the atoms in the middle of the
  cell. This acts only along the axes that have vacuum (a slab, a
  chain, or a molecule in a box); it is an error if there is none.

* `INVERSION`: the inversion center of the space group closest to the
  current origin. It is an error if the space group has no inversion
  center.

The ATOM and INVERSION origins refer to the original cell. CM and
CENTER depend on the contents of the cell, so they can only be used
when ORIGIN is given on its own, not together with the lattice vectors
of a new cell. Along the axes that have vacuum, CM first gathers the
atoms on one side of it, so the result does not depend on whether the
slab or the molecule straddles the cell boundary. When the ORIGIN
keyword is used on its own, only the origin is moved and the lattice
vectors stay the same:
~~~
NEWCELL ORIGIN ATOM 3
~~~

The NEWCELL keyword is useful for building supercells or for
performing routine but tedious crystallographic transformations. For
instance, given a face-centered cubic lattice and the conventional
cubic cell one can find the primitive (rhombohedral) cell by doing:
~~~
CRYSTAL LIBRARY mgo
NEWCELL 1/2 1/2 0 1/2 0 1/2 0 1/2 1/2
~~~
Likewise, if the current cell is rhombohedral, the same NEWCELL order
but including the INVERSE keyword transforms to the cubic. That is:
~~~
CRYSTAL LIBRARY mgo
NEWCELL 1/2 1/2 0 1/2 0 1/2 0 1/2 1/2
NEWCELL 1/2 1/2 0 1/2 0 1/2 0 1/2 1/2 INVERSE
~~~
gives a unit cell and crystal structure description that is equivalent
to the initial one read from the library.

NEWCELL also admits specific keywords that perform common
transformations to certain cells of interest. The cell can be
transformed to:

* STANDARD: standard (canonical) unit cell.

* PRIMITIVE: standard primitive unit cell. Does not transform the cell
  if the unit cell is already primitive.

* PRIMSTD: standard primitive unit cell. Does the transformation even
  if the current unit cell is primitive.

* NIGGLI: Niggli-reduced cell for the current lattice. Use a NEWCELL
  PRIMITIVE first to get the primitive Niggli cell.

* DELAUNAY: Delaunay-reduced cell for the current lattice. Use a
  NEWCELL PRIMITIVE first to get the primitive Delaunay cell.

The ORIENT keyword finds a cell with one of its axes oriented
relative to the lattice. With `HKL`, the indices are the Miller
indices of a family of lattice planes, referred to the current
cell. Two of the axes of the new cell are the shortest lattice vectors
in the plane, at an obtuse angle, and the third axis is the shortest
lattice vector perpendicular to the plane, on the side to which the
(hkl) normal points. This vector may cross several lattice planes, in
which case the new cell is not primitive. If the lattice has no vector
perpendicular to the plane, which is the usual case in lattices with
low symmetry, or if that vector crosses more than 100 planes, the
third axis is the lattice vector that goes from one plane to the next,
chosen as close to the normal as possible. The PRIMITIVE keyword
requests this last choice of the third axis in all cases, so the new
cell is always primitive, at the cost of an axis that in general is
not perpendicular to the plane. With
`UVW`, the indices are a lattice direction referred to the current
cell: one axis of the new cell is the shortest lattice vector along
[uvw], and the other two are the shortest lattice vectors that
complete a primitive cell with it, at an obtuse angle. The first of
them is the shortest lattice vector that can be an axis next to
[uvw], and the second is the shortest that goes with both. If several
vectors of the same length can be the first, the one that allows the
shortest second vector is used and, if they are still equivalent, the
one closest to perpendicular to [uvw]. In general, these two vectors
are not perpendicular to [uvw]. For directions with very large
indices, the search for the shortest vectors is not carried out, and
the two axes are short lattice vectors close to perpendicular to
[uvw], but not necessarily the shortest. The optional `A`, `B` or `C`
keyword chooses the axis of the new cell that goes out of the plane
(HKL) or along the direction (UVW); the default is C. The other two
axes follow in cyclic order, so the new cell is always
right-handed. The search uses the whole lattice, centering vectors
included, so the result does not depend on whether the current cell
is primitive: the UVW cell is always primitive (PRIMITIVE has no
effect on it), and the HKL cell is primitive unless the axis
perpendicular to the plane crosses several planes. As in the first form
of NEWCELL, the optional ORIGIN keyword translates the origin of the
new cell, to a point in crystallographic coordinates of the original
cell or to one of the other choices (ATOM or INVERSION). The
axis, PRIMITIVE and ORIGIN can be given in any order after the
indices. For instance, in the conventional cell of a face-centered
cubic metal:
~~~
CRYSTAL LIBRARY cu
NEWCELL ORIENT HKL 1 1 1
~~~
gives a hexagonal cell with three atoms: a and b are in the (111)
plane at 120 degrees, and c is perpendicular to it and spans the three
close-packed layers of the stacking sequence. With PRIMITIVE,
~~~
NEWCELL ORIENT HKL 1 1 1 PRIMITIVE
~~~
a and b are the same but c goes to the next close-packed layer, and
the cell is a primitive cell with one atom. In the same crystal,
~~~
NEWCELL ORIENT UVW 1 1 0
~~~
gives a primitive cell with one atom, in which c is the
nearest-neighbor vector along [110] and a and b are two other
nearest-neighbor vectors.

The origin is not translated by the other keywords. The REFINE
keyword can be used in combination with STANDARD, PRIMITIVE, or
PRIMSTD. If REFINE is used, then the atomic positions are idealized
according to the space group symmetry operations. For instance, an
atomic coordinate of 0.333 may become 0.3333333... in a hexagonal
space group. These transformations use the
[spglib](https://atztogo.github.io/spglib/) library. Please consult
the spglib manual for more information.

The keyword `NICE` can be used to activate a mode of operation of
`NEWCELL` that does not effect any cell transformation. Instead,
`NICE` examines all possible supercells of the currently loaded cell
containing a number of cells up to `inice.i` (default: 64). For a
given integer `n` between 1 and `inice.i`, all distinct supercells
with size `n` (i.e. comprising `n` current cells) are examined and the
transformation to the "nicest" supercell is reported. The niceness of
a supercell is a number between 0 and 1 determined by the size of the
largest sphere it can contain (higher is nicer). The nicest supercell
possible is cubic and has a niceness of 1. Supercells related by a
symmetry operation of the crystal are the same supercell up to
orientation and are considered only once; each supercell is reported
in the basis with the largest inscribed sphere.

For each size, the output of `NEWCELL NICE` gives the radius of the
largest sphere the chosen supercell can contain (`rmax`), its
niceness, the number of symmetry operations of the crystal that are
compatible with the supercell lattice (`nops`), the number of
independent atoms (`nindep`) and of displaced structures (`ndisp`)
that the finite-difference phonon calculation in `VIBRATIONS
CREATE_DISPLACEMENTS` would need in that supercell, and the
transformation to use with `NEWCELL` to obtain it. A supercell keeps
only those operations of the crystal that map the supercell lattice
onto itself, and fewer operations means more displaced structures; a
nice supercell can therefore be expensive for a phonon calculation.
If several supercells of the same size are equally nice, the one with
the most symmetry operations is chosen. The symmetry used is the
current symmetry of the crystal (as found when it was loaded, or as
modified by `SYM`), so a crystal loaded without symmetry shows six
displacements per atom.

If `MINDISP` is given, the criterion changes: for each size, the
supercell with the fewest displaced structures is chosen and, if
there are several, the nicest of them. This typically selects the
supercells that keep the whole point group of the crystal, which for
some sizes may be very skewed (for a tetragonal crystal and a prime
size `n`, the only such supercell is the 1x1x`n` stack). To make the
price visible, the table includes an additional column (`rmax0`) with
the radius of the nicest supercell of the same size. The `NICE`
option of `VIBRATIONS CREATE_DISPLACEMENTS` uses the same procedure
to choose the supercell for the phonon calculation.

The keyword `REACH` works like `NICE` (it does not transform the cell
either) but uses a different criterion to rank the supercells. For
each size `n` between 1 and `ireach.i` (default: 64), all distinct
supercells of size `n` are examined and the one with the longest
reach is reported. The reach of a supercell is half the length of the
shortest lattice vector of the superlattice: two atoms closer than the
reach can never be mistaken for periodic images of each other in the
supercell. Unlike the niceness, the reach depends only on the
superlattice and not on the choice of supercell basis, so each
supercell is reported in its Delaunay-reduced basis (the cell
obtained by applying `NEWCELL DELAUNAY` to it).

For each size, the output of `NEWCELL REACH` gives the reach of the
chosen supercell (`reach`), the number of compatible symmetry
operations (`nops`), the number of independent atoms (`nindep`) and of
displaced structures (`ndisp`), and the transformation to use with
`NEWCELL` to obtain it, all with the same meaning as in `NICE`. Many
supercells of the same size often share the longest reach; in that
case, the one with the most symmetry operations is chosen, then the
one with the fewest displaced structures, then the nicest. If
`MINDISP` is given, the supercell with the longest reach among those
with the fewest displaced structures is chosen, and an additional
column (`reach0`) gives the reach of the longest-reach supercell of
the same size, for comparison. `NICE` and `REACH` cannot be used in
the same `NEWCELL` command.

## Calculate Atomic Environments (ENVIRON) {#c2-environ}

The ENVIRON keyword prints lists of neighbor atoms:
~~~
ENVIRON [DIST dist.r] [POINT x0.r y0.r z0.r|ATOM at.s/iat.i|CELATOM iat.i]
[BY by.s/iby.i] [SHELL|SHELLS]
~~~
If POINT is given, print the atomic neighbors around the point with
coordinates (`x0.r` `y0.r` `z0.r`) in crystallographic coordinates
(crystal) or or molecular Cartesian coordinates (molecule, default
units: angstrom). Instead, if ATOM is given, print the neighbors
around atom `iat.i` from the non-equivalent atom list or around every
atom with atomic symbol `at.s` (converted internally to atomic
number). If CELATOM is used, then print the environment around atom
iat.i from the complete list.  If neither POINT nor ATOM nor CELATOM
are given, print the environments of all non-equivalent atoms in the
unit cell.

By default, the environments extend up to 5 angstrom from the central
point. The DIST keyword can be used to change this value (by default,
`dist.r` is in bohr in crystals and angstrom in molecules). The BY
keyword allows filtering the neighbor list to print only certain kinds
of atoms. If `iby.i` is given, print only atoms whose non-equivalent ID
is the same as `iby.i`. If `by.s` is given, print only atoms with the same
atomic symbol as `by.s` (converted internally to atomic number). If
SHELLS (or SHELL) is given, group the neighbors in shells by distance
(1e-2 atomic distance threshold for atoms in the same shell) and
non-equivalent ID.

## Calculate Coordination Polyhedra (POLYHEDRA) {#c2-polyhedra}

The POLYHEDRA keyword calculates the coordination polyhedra in a
periodic solid:
~~~
POLYHEDRA atcenter.s atvertex.s [[rmin.r] rmax.r]
~~~
The polyhedra are built with atom `atcenter.s` as the center and
`atvertex.s` as the vertices. These strings can refer to an atomic
species, if such species exists in the current structure. If not, then
the symbols are converted to atomic numbers, and these are used
instead. By default, the distance range to consider the central and
vertex atom are coordinated is from zero to the sum of covalent radii
times the [BONDFACTOR](/critic2/manual/misc/#c2-bondfactor). If a
single number (`rmax.r`) is indicated at the end of the POLYHEDRA
command, then the distance range goes from zero to `rmax.r`. If two
numbers are indicated, then the distance range goes from `rmax.r` to
`rmin.r`.

The output of the POLYHEDRA keyword contains a list of non-equivalent
atoms of type `atcenter.s` that have a coordination polyhedron. The
number of vertices, minimum and maximum vertex-center distance, number
of faces, and polyhedron volume are printed.

## Effective Coordination Number (ECON) {#c2-econ}

The coordination number of an atom is typically defined as the number
of neighbors that are closest to that atom. This definition can be
unsatisfactory for situations where there is a range of bond lengths
around the central atom. To address these complex cases, the
calculation of an effective coordination number (ECoN) was introduced
by Hoppe in 1979. The ECoN of a given atom is calculated by assigning
to each atom around it a weight based on their distance. The original
procedure is described in
[Hoppe, Z. Kristallogr. 150 (1979) 23](http://dx.doi.org/10.1524/zkri.1979.150.14.23)
and examined in detail in
[Nespolo, Acta Cryst. B, 72 (2016) 51](http://dx.doi.org/10.1107/S2052520615019472).

The implementation of ECoN in critic2 is slightly different from those
two references in that we do not require the user to define
coordination polyhedra for the calculation. Instead, the ECoN in
critic2 is calculated as a formula that takes into account the
distances from the central atom to all other atoms in the
crystal. There are two variants of ECoN: iterative, calculated using a
self-consistent procedure, and non-iterative.

For a given atom, the ECoN is defined as:
\begin{equation}
{\rm ECoN} = \sum_{i} w_{i}
\end{equation}
where the sum runs over all the atoms in the environment of the chosen
central atom (or a subset of atoms belonging to a certain species, see
below). The weight of the ith atom ($$w_{i}$$) is defined as:
\begin{equation}
w_{i} = \exp\left[1-\left(\frac{d_{i}}{d_{\rm av}}\right)^6\right]
\end{equation}
with $$d_{i}$$ the distance to atom $$i$$. In the non-iterative
variant of ECoN, $$d_{\rm av}$$ is the weighted average distance,
defined as:
\begin{equation}
d_{\rm av} = \frac{\sum_{i} d_{i}\exp\left[1-\left(\frac{d_{i}}{d_{\rm min}}\right)^6\right]}
{\sum_{i}\exp\left[1-\left(\frac{d_{i}}{d_{\rm min}}\right)^6\right]}
\end{equation}
where $$d_{\rm min}$$ is the shortest distance to the central atom for
the considered atomic species. In contrast, the iterative variant of
ECoN calculates the weighted average distance by solving the
non-linear equation:
\begin{equation}
d_{\rm av}^{\rm it} = \frac{\sum_{i} d_{i}\exp\left[1-\left(\frac{d_{i}}{d_{\rm av}^{\rm it}}\right)^6\right]}
{\sum_{i}\exp\left[1-\left(\frac{d_{i}}{d_{\rm av}^{\rm it}}\right)^6\right]}
\end{equation}
which is done using a self-consistent iterative procedure.

A typical output for the ECoN keyword is:
~~~
# nid->spc   name(nid)->name(spc)     econ      1econ       nd         1nd
   1 -> *          Ti -> *           5.9754     5.9743     3.6805     3.6804
   1 -> 1          Ti -> Ti          4.8730     4.7197     5.8587     5.8302
   1 -> 2          Ti -> O           5.9754     5.9742     3.6805     3.6804
   2 -> *           O -> *           3.2704     3.2170     3.7153     3.7056
   2 -> 1           O -> Ti          2.9877     2.9871     3.6805     3.6804
   2 -> 2           O -> O           7.9476     6.4604     5.1286     4.9802
~~~
where `nid` represents the non-equivalent atom ID of the central atom
for which the ECoN is calculated and the values corresponding to
different `spc` are obtained by considering the distances to atoms
belonging to those atomic species only (`spc=1`, `2`, etc.) or to all
atoms regardless of species (`spc=*`). Critic2 reports the
iterative ECoN (`econ`), non-iterative ECoN (`1econ`), iterative
weighted average distance (`nd`, $$d_{\rm av}^{\rm it}$$), and
non-iterative weighted average distance (`1nd`, $$d_{\rm av}$$).

## Pair and Triplet Coordination Numbers (COORD) {#c2-coord}

The COORD keyword calculates pair and triplet coordination numbers:
~~~
COORD [DIST dist.r] [FAC fac.r]
~~~
By default two atoms are coordinated if they are within `fac.r` times
the sum of their covalent radii. By default, `fac.r` is equal to the
[BONDFACTOR](/critic2/manual/misc/#c2-bondfactor) and the internal
list of covalent radii is used (see the
[RADII](/critic2/manual/misc/#c2-radii) keyword). The value of `fac.r`
can be changed with the FAC keyword. The atomic radii for atomic
species can be changed with using the [RADII keyword](/critic2/manual/misc/#c2-radii).
If the DIST keyword is used, all atoms within a distance `dist.r` are
coordinated.

On output, COORD will list the number of coordinated pairs per atom in
the unit cell and per atomic species. In addition, it will also list
all coordinated triplets X-Y-Z, where Y runs over all atoms in the
unit cell and over all atomic species.

## Packing Ratio (PACKING) {#c2-packing}
The PACKING keyword computes the packing ratio of the crystal.
~~~
PACKING {COV|VDW|} [PREC prec.r]
~~~
With VDW, use the van der Waals radii. With COV, use the covalent
radii. If neither VDW nor COV are used, use half of the nearest
neighbor distance (in this case, the spheres would not overlap).

In the VDW and COV cases, the calculation is done using a Monte-Carlo
sampling of the unit cell. The PREC keyword allows controlling the
precision of this calculation. PREC corresponds to the standard
deviation in the van der Waals volume divided by the volume
itself. The default `prec.r` is 0.01. The van der Waals and covalent
radii can be changed using the [RADII](/critic2/manual/misc/#c2-radii)
keyword.

## Van der Waals Volume (VDW) {#c2-vdw}
The VDW keyword calculates the van der Waals volume of a crystal or
molecule.
~~~
VDW [PREC prec.r]
~~~
The calculation is done using a Monte-Carlo sampling of the unit cell
or the molecular volume. The PREC keyword allows controlling the
precision of this calculation. PREC corresponds to the standard
deviation in the van der Waals volume divided by the volume
itself. The default `prec.r` is 0.01. The van der Waals radii are
taken from the internal tables, and they can be changed using the
[RADII](/critic2/manual/misc/#c2-radii) keyword.

## Identify Atoms in the Structure Given Their Coordinates (IDENTIFY) {#c2-identify}

The IDENTIFY keyword identifies the coordinates in the user input by
matching them against the internal list of atoms and critical points:
~~~
IDENTIFY [ANG|ANGSTROM|BOHR|AU|CRYST]
 x.r y.r z.r [ANG|ANGSTROM|BOHR|AU|CRYST]
 ...
 file.xyz
ENDIDENTIFY/END
IDENTIFY file.xyz
~~~
If a coordinate is close (1e-4 bohr) to an atom or CP, the
corresponding indices as well as the coordinates are written to the
output. The input can come as either the coordinates of the points
themselves or a filename pointing to an `.xyz` file. IDENTIFY can be
used in environment mode (IDENTIFY/ENDIDENTIFY, with several lines of
input) or as a single command when applying it to a single `.xyz`
file.

The default units are crystallographic coordinates in crystals and
molecular Cartesian coordinates in molecules (default unit:
angstrom). However, these units can be modified with one of the
keywords that follow the IDENTIFY command. For specific points, the
unit can be changed by specifying the same keywords after the three
coordinates. The units in the `.xyz` file are angstrom (the xyz file
also has to have the usual syntax, with the number of atoms in the
first line and the title, or a blank line, in the second line).

In addition to the identity of the points, if any, critic2 also
provides the vertices of the cube that encompasses all the points in
the list that did match an atom or CP.

## Point-Charge Electrostatic Energy (EWALD) {#c2-ewald}

The EWALD keyword calculates the electrostatic energy of the lattice
of point charges using Ewald's method:
~~~
EWALD at1.s q1.r [at2.s q2.r] ...
~~~
The atomic charges are required and are given as pairs of atomic
species (`at1.s`, `at2.s`,...) and charges (`q1.r`, `q2.r`,...). Real
numbers for the charges are acceptable. All atoms in the system must
be assigned a non-zero charge.

## Reorder Atoms in a Molecule or Molecular Crystal (MOLREORDER) {#c2-molreorder}

The MOLREORDER keyword reorders the atoms in a target molecule or all
the molecules in a target molecular crystal to have the same atomic
sequence as in a template molecule. The syntax is:
~~~
MOLREORDER {.|template.s} {.|target.s} [WRITE file.s] [MOVEATOMS] [INV] [UMEYAMA|ULLMANN]
~~~
The template molecule is in file `template.s`. The target structure
file `target.s` must contain either a molecule or a molecular
crystal. If `target.s` is a molecule, it must contain the same number
and types of atoms as the template. If `target.s` is a molecular
crystal, its asymmetric unit must have an integer number of molecules
(Z', see the WHOLEMOLS option in
[SYMM/SYM](/critic2/manual/crystal/#c2-symm)). In addition, all
molecular fragments in the target crystal must have the same number
and atom types as the template. On output, the atoms in structure
`target.s` are reordered such that they are in the same sequence as
`template.s`. A dot (".") given as either the template (`template.s`)
or target (`target.s`) files instructs critic2 to use the currently
loaded structure (with a previous CRYSTAL/MOLECULE command); it is an
error if there is none.

MOLREORDER can use two different algorithms to solve the atomic
sequence reordering problem:

* The Umeyama approach (keyword: UMEYAMA) uses a weighted graph
  matching method based on the algorithm proposed in
  [Umeyama, S., IEEE PAMI, 10 (1988) 695-703](http://dx.doi.org/10.1109/34.6778).
  Umeyama's method is non-iterative, but approximate. It pairs atoms of
  the same element, but if there are significant differences between
  the structures being compared, or if they are highly symmetric,
  UMEYAMA may find the wrong atomic permutation, so it is a good idea
  to always check that the RMS in the output is small.

* The Ullmann approach (keyword: ULLMANN) uses a modified version of
  Ullmann's subgraph matching algorithm ([Ullmann, J. R., J. ACM 23 (1976) 31-42](https://doi.org/10.1145/321921.321925)).
  This method finds all possible matching sequences based on graph
  connectivity alone, then selects the sequence with lowest RMS upon
  molecular rotation. Atoms with a single bond (hydrogens,
  halogens,...) are not permuted in this search: once the rest of the
  molecule is matched, each of them is paired with the closest atom of
  the same element bonded to the matching atom. ULLMANN is more
  reliable than UMEYAMA but may become expensive for large molecules
  with a very symmetric skeleton. This is the default.

Once the atoms are in the correct sequence, the RMS is obtained by
calculating the rotation matrix that yields the best match, in the
least squares sense, between the template and the reordered
structure(s). The MOLREORDER keyword does not require having any
molecular or crystal structure loaded.

If WRITE is used followed by a file name `file.s`, the output
structure with its atoms in the same order as the template is written
to that file. In addition, if MOVEATOMS is used, the atoms in the
structure written to `file.s` are moved to match the structure of the
template molecule. If INV is used, inversion operations are allowed.

## Move Atoms in a Molecular Crystal to Match Molecules (MOLMOVE) {#c2-molmove}

The `MOLMOVE` keyword is used to modify the atomic positions in a
molecular crystal in such a way that the structures of its fragments
are identical to a set of molecules provided by the user. This is
useful when the molecules in a molecular crystal are extracted (with
the `NMER 1 ONEMOTIF` options of the [WRITE](/critic2/manual/write/)
command), then their structure is modified, most commonly by running a
geometry relaxation in the gas-phase, and then the new molecular
structures need to be re-packed back into the crystal structure. The
syntax for the `MOLMOVE` keyword is:
~~~
MOLMOVE mol1.s mol2.s ... moln.s target.s new.s
~~~
The molecular crystal that needs to be modified (`target.s`) must be
composed of `n` fragments, and `n` molecular structures have to be
given first (`mol1.s` to `moln.s`). The molecular structures can be
given in any order, but their centers of mass and atomic sequence must
be the same as the fragments in the target molecular crystal. Using
the `NMER 1 ONEMOTIF` options to `WRITE` the molecules in a molecular
crystal ensures that the order and centers of mass of the molecular
fragments are correct. The file name where the repacked molecular
structure will be written must be given at the end of the command
(`new.s`).

## Calculate Dimensions of Uniform k-Point Grids (KPOINTS) {#c2-kpoints}

The KPOINTS keyword:
~~~
KPOINTS [rk.r] [RKMAX rkmax.r]
~~~
calculates the number of k-points in each direction (nk1, nk2, nk3) of
a uniform k-point grid with density given by length parameter $$R_k$$
(`rk.r`). More k-points are allocated in short directions of the
crystal according to [VASP's formula](https://www.vasp.at/wiki/index.php/KPOINTS):
\begin{equation}
n_i = \text{int}\left[\text{max}\left(1,R_k |{\rm b}_i| + \frac{1}{2}\right)\right]
\end{equation}
where $$n_i$$ is the number of k-points in direction i and $$|{\rm
b}_i|$$ is the length of the ith reciprocal lattice vector.

If the KPOINTS keyword is used without any further input, critic2
lists all the distinct uniform k-point grids for values of `rk.r` from
zero up to a value equal to `rkmax.r`, which can be modified with the
optional RKMAX keyword (default: 100 bohr). If a number `rk.r` follows
KPOINTS, the k-point grid dimensions are calculated only for that value.

## Print the Brillouin Zone Geometry (BZ) {#c2-bz}

The BZ keyword:
~~~
BZ [SPECIAL]
~~~
calculates and prints the geometry of the Brillouin cell for the
currently loaded crystal: the reciprocal lattice vectors and
parameters, the vertices and faces of the first Brillouin zone, and
the lattice vectors of the neighboring cells that share a face with it.
The reciprocal lattice vectors follow the crystallographic convention
($${\rm a}^* = ({\rm b}\times{\rm c})/V$$, with no factor of
$$2\pi$$).

If the SPECIAL keyword is given, critic2 also prints the special
(high-symmetry) k-points of the Brillouin zone and the suggested band
structure path, following the HPKOT method of
[Hinuma et al., Comput. Mater. Sci. 128 (2017) 140](https://doi.org/10.1016/j.commatsci.2016.10.015)
as implemented in [SeeK-path](https://github.com/giovannipizzi/seekpath).
The space group is found with spglib and used to assign the crystal to
one of the 29 extended Bravais lattices of HPKOT (e.g. cF2, tI1, mC3),
which determines the set of points and the path. The points are
labeled as in HPKOT (GAMMA, X, L, SIGMA_0, ...), and their coordinates
are given in the reciprocal cell of the crystal as loaded, regardless
of the orientation or the setting of the cell, together with their
distance to the origin. If the cell of the crystal is not primitive
(for instance, a centered conventional cell), a second table gives the
coordinates in the standard primitive reciprocal cell of HPKOT, along
with the primitive reciprocal lattice vectors expressed in the
reciprocal basis of the crystal. The band path is written as a list of
point labels, with consecutive segments joined by hyphens and
discontinuities marked with a vertical bar (for instance,
`GAMMA-X-U | K-GAMMA-L-W-X`).

## Edit the structure (EDIT) {#c2-edit}

This keyword can be used to edit the currently loaded molecular or
crystal structure. The syntax of the EDIT environment is:
~~~
EDIT
 DELETE {ATOM|ATOMS} id1.i id2.i ...
 DELETE {MOLECULE|MOLECULES} id1.i id2.i ...
 DELETE {HYDROGEN|HYDROGENS}
 MOVE id.i x.r y.r z.r [BOHR|ANG] [NNEQ] [RELATIVE]
 CELLMOVE {A|B|C|ALPHA|BETA|GAMMA|V|VOL|VOLUME} r.r [BOHR|ANG] [RELATIVE] [FRACTION]
 VACUUM {A|B|C} len.r [BOHR|ANG] [CENTER|BOTTOM] [CUT x.r] [ORTHOGONAL] [KEEPMOL]
 RELAX ff.s [file.s] [thresh.r]
ENDEDIT
~~~
The `EDIT` keyword also accepts a single edit action on the same line
(for instance, `EDIT RELAX uff`), in which case the `ENDEDIT` (or
`END`) terminator is not needed.

Each line in the `EDIT` environment carries out an edit in the
structure. The list of possible editing actions includes:

* `DELETE {ATOM|ATOMS} id1.i id2.i ...`: delete cell atoms with IDs
  `id1.i`, `id2.i`, etc. After the atoms are deleted, recalculate the
  symmetry operations and bond connectivity.

* `DELETE {MOLECULE|MOLECULES} id1.i id2.i ...`: delete molecules with
  IDs `id1.i`, `id2.i`, etc. After the molecules are deleted,
  recalculate the symmetry operations and bond connectivity.

* `DELETE {HYDROGEN|HYDROGENS}`: delete all hydrogens.

* `MOVE`: moves atom with complete list ID `id.i` (or non-equivalent
  list ID `id.i`, if the `NNEQ` flag is present) to position `x.r y.r
  z.r`. If the system is a crystal, the coordinates are fractional; if
  it is a molecule, the coordinates are Cartesian (default angstrom,
  unless changed with
  [UNITS](/critic2/manual/inputoutput/#c2-units)). If `BOHR` or `ANG`,
  interpret the coordinates as Cartesian with the corresponding
  units. If `RELATIVE`, the coordinates indicate movement relative to
  the atom's current position.

* `CELLMOVE`: modify the indicated unit cell parameter (length or
  angle in degrees) or the unit cell volume (isotropic scaling). If
  `r.r` and no other keyword is given, set the cell parameter to
  `r.r`. If BOHR or ANG, use the indicated units (default: BOHR unless
  changed with [UNITS](/critic2/manual/inputoutput/#c2-units)). If
  modifying the volume, BOHR and ANG indicate the corresponding cubed
  units. If RELATIVE is given, add `r.r` to the current value of the
  parameter. If FRACTION is given, multiply the current value of the
  parameter with `r.r`.

* `VACUUM`: set the vacuum along the given axis to `len.r` (crystals
  only). The contents of the cell are cut by a plane parallel to the
  other two axes, and the cell is made longer or shorter along the
  axis until the distance between the atoms on both sides of the cut
  is `len.r`. This distance is measured along the perpendicular to the
  other two axes. The units are bohr unless changed with
  [UNITS](/critic2/manual/inputoutput/#c2-units) or with the BOHR and
  ANG keywords. Unlike `CELLMOVE`, which keeps the fractional
  coordinates and stretches the structure, `VACUUM` does not change
  any interatomic distance within the slab, and it can also be used to
  reduce or remove the vacuum of a slab. The new cell cannot be less
  than 1 bohr high along the perpendicular to the other two axes.

  By default, the cut is made in the middle of the largest empty gap
  along the axis, which is the existing vacuum in a slab and the
  widest spacing between atomic planes in a bulk crystal (the first
  one from the origin of the cell, if several spacings are equal).
  With `CUT x.r`, the cell is cut at fractional coordinate `x.r`
  along the axis instead: the atoms below the cut go to the top of the
  slab, and an atom exactly at the cut stays at the bottom. For
  instance, in a cell with atomic planes at fractional coordinates 0
  and 1/2 along c, `CUT 0.5` gives a slab whose bottom plane is the
  one at 1/2.

  The slab is placed in the middle of the new cell (CENTER, the
  default) or with its lowest atom at fractional coordinate zero and
  all the vacuum above it (BOTTOM). The new axis has the same
  direction as the old one, so the fractional coordinates of the atoms
  along the other two axes do not change. If ORTHOGONAL is given, the
  axis is made perpendicular to the other two instead, and the atoms
  keep their Cartesian positions. This is only meaningful if there is
  enough vacuum to separate the slab from its periodic images, because
  it changes how they are stacked. If KEEPMOL is given, the molecules
  are kept whole, and so are the bonded layers and chains that are not
  periodic along the axis: the cut divides the centers of the molecules
  instead of the atoms, so no molecule is cut (if the molecules on both sides
  of the cut interlock, the vacuum is measured between the atoms that
  reach the farthest). If the cell already has the requested vacuum,
  with the slab at the requested position and, with ORTHOGONAL, the
  axis already perpendicular to the other two, the structure is left
  as it is. For instance, a (111) slab of a cubic crystal, three cells
  thick and with 15 angstrom of vacuum, is:
~~~
NEWCELL ORIENT HKL 1 1 1
NEWCELL 1 1 3
EDIT VACUUM C 15 ANG
~~~

* `RELAX ff.s [file.s] [thresh.r]`: relax the currently loaded
  structure to its nearest local energy minimum using the force field
  `ff.s`, then replace the structure with the relaxed geometry. The
  optimization uses the
  [FIRE algorithm](https://doi.org/10.1103/PhysRevLett.97.170201)
  and echoes the energy and the maximum atomic force at each step to
  the output. Convergence is declared when the maximum atomic force
  falls below `thresh.r`, in hartree/bohr (default: `1e-4`). For
  crystals, only the atomic positions are relaxed; the unit cell is
  kept fixed.

  The force field `ff.s` is one of the identifiers listed under
  [Force fields for geometry relaxation and dynamics](#c2-forcefields)
  below. The optional `file.s` applies to the `eam` force field only,
  and is the potential file to use; if it is absent, critic2 picks one
  from its own catalogue of potentials (see `eam` below). A file name
  that would parse as a number must be given as such: an argument that
  is a valid number is always read as `thresh.r`.

## Force Fields for Geometry Relaxation and Dynamics {#c2-forcefields}

Critic2 can use several force fields to compute energies, forces, and
stresses for a molecule or crystal. These are used by the
[EDIT RELAX](#c2-edit) action, by the
[WRITE BULK MD](/critic2/manual/write/#c2-writebulk) keyword, and by
the interactive dynamics window of the graphical user interface.

All of these operations are **fixed-cell**: for crystals, only the
atomic positions evolve, and the unit cell (both its volume and its
shape) is held fixed. Critic2 does not currently relax the lattice or
run variable-cell dynamics (there is no barostat), so the cell
parameters of the generated or relaxed structures are always those of
the input structure.

The available force-field identifiers (`ff.s`) are:

* `uff`: the built-in [Universal Force Field
  (UFF)](https://doi.org/10.1021/ja00051a040). Applicable to any
  system.

* `dreiding`: the built-in [DREIDING force
  field](https://doi.org/10.1021/j100389a010). Available only when
  every atom in the system is parametrized by DREIDING.

* `eam`: a tabulated [embedded-atom
  method](https://doi.org/10.1103/PhysRevB.29.6443) (EAM) potential,
  read from a file in the LAMMPS/DYNAMO `setfl` (`.eam.alloy`) or
  `eam/fs` (`.eam.fs`) format. This is the force field of choice for
  metals, where UFF is qualitatively wrong.

  The potential file can be given explicitly on the
  [EDIT RELAX](#c2-edit) line. Otherwise critic2 uses the first
  potential in its catalogue (the `eam/` subdirectory of the critic2
  data directory) whose elements cover every species in the system,
  and the potential actually used is echoed to the output. The
  shipped catalogue covers Ag, Al, Au, Co, Cr, Cu, Fe, Mg, Mo, Ni, Pb,
  Pd, Pt, Ta, Ti, V, W and Zr, plus a number of specifically fitted
  alloy potentials. For any other element, supply the file explicitly
  or add it to the catalogue with the `tools/add-eam-potential.sh`
  script; see the `README` in the catalogue directory for the sources,
  the citations to use, and their licences.

* `tip4p`: the built-in TIP4P water model. Available only for systems
  made up entirely of water molecules.

* `gfn2` (or `gfn2-xtb`): the [GFN2-xTB](https://doi.org/10.1021/acs.jctc.8b01176)
  semiempirical tight-binding method. Requires compiling critic2 with
  the [tblite library](/critic2/installation/#c2-tblite).

* `gfn1` (or `gfn1-xtb`): the [GFN1-xTB](https://doi.org/10.1021/acs.jctc.7b00118)
  semiempirical tight-binding method. Requires the
  [tblite library](/critic2/installation/#c2-tblite).

* `gfnff` (or `gfn-ff`): the [GFN-FF](https://doi.org/10.1002/anie.202004239)
  general force field. Requires compiling critic2 with the
  [xtb library](/critic2/installation/#c2-xtb). **Available for
  molecules only.** The xtb library does compute periodic GFN-FF
  energies, but it wraps atoms back into the unit cell on every
  evaluation while holding the GFN-FF bond topology fixed at the
  geometry it was built from, so the energy is discontinuous whenever
  an atom crosses a cell face, and it does not make the GFN-FF stress
  available through its interface.

## Fit experimental X-ray powder diffraction patterns (XRPD) {#c2-xrpd}

The XRPD keyword implements a set of tools to fit experimental X-ray
powder diffraction patterns. This keyword is a helper for comparing
crystal structures against experimental powder patterns using the
[COMPAREVC](#c2-comparevc) keyword. The syntax is:
~~~
XRPD BACKGROUND source_xy.s outbckgnd_xy.s [nknot.i] [NOCOUNTS] [NOISE sigma.r]
                [AMORPHOUS amorphous_xy.s] [SCALE s.r]
XRPD FIT source_xy.s [ymax_peakdetect.r] [nadj.i] [LAMBDA l.r] [FPOL fpol.r]
         [FWHMMAX w.r] [DROPBROAD]
XRPD REFIT source_xy.s source_peaks.s [LAMBDA l.r] [FPOL fpol.r] [FWHMMAX w.r] [DROPBROAD]
~~~
In all cases, the xy file (`source_xy.s`) corresponds to a
(experimental) powder diffraction pattern, possibly a very low quality
pattern, given as a two-column text file. The first column is the
$$2\theta$$ and the second column is the profile intensity. Other
columns, comments ("#"), and blank lines are ignored.

There are three modes of operation in XRPD:

- The BACKGROUND keyword calculates the background for the experimental
  pattern contained in the xy file `source_xy.s` using
  [David and Sivia's method](http://dx.doi.org/10.1107/S0021889801004332) based
  on Bayesian analysis. The background is represented by a spline with
  `nknot.i` knots (default: 20). The reflection angles,
  background-subtracted pattern, the background itself, and the original pattern
  are written in that order to `outbckgnd_xy.s`, which can then be used
  as input for XRPD FIT.

  The estimation of the background requires the standard deviation
  of each point in the pattern. By default, it is the square root of
  the intensity, which is correct if the intensities are numbers of
  counts. If the intensities have been normalized or scaled, this is
  not the case, and the result depends on their units: use the
  NOCOUNTS keyword. With NOCOUNTS, the noise in the pattern is
  estimated from the pattern itself (from the second differences of
  consecutive points, which cancel the smooth part of the signal),
  and the same standard deviation is used for all points. NOCOUNTS is
  applied automatically if the pattern has zero or negative
  intensities. The model used and the estimated noise are written to
  the output. In patterns with a high signal-to-noise ratio, where
  the square root of the normalized intensity can be much larger than
  the actual noise, NOCOUNTS gives a background that follows the
  lower envelope of the pattern much more closely, including the
  broad features of an amorphous halo. Some caveats apply:

  * The estimate of the noise assumes that the noise in consecutive
    points is independent. If the pattern has been smoothed,
    interpolated or rebinned to a finer step, the estimate is too low
    (very much so for an interpolated pattern), and the background
    follows the lower envelope of the points instead of their mean.
    In those cases, give the standard deviation of the intensities
    with the NOISE keyword (`sigma.r`, in the units of the
    intensities in the pattern), which is then used for all points
    instead of the estimate or the square root of the intensities
    (NOISE implies NOCOUNTS). Below the actual noise, a larger value
    places the background higher, closer to the mean of the points
    between peaks. Values much larger than the actual noise are not
    meaningful, and give a wrong background.

  * If the pattern does contain counts, NOCOUNTS places the
    background lower than the default where the intensity is high (by
    up to one standard deviation of the counts at the top of a strong
    amorphous halo), because the same standard deviation is used for
    all points.

  * With or without NOCOUNTS, the method is robust only to points
    above the background (the peaks). A point far below its neighbors
    (for instance, a dead or masked detector channel set to zero)
    pulls the background down, and should be removed from the pattern.

  If the sample contains an amorphous phase and its pattern has been
  measured separately (for instance, the glass or the liquid before
  crystallization), the AMORPHOUS keyword can be used to give the xy
  file with that pattern (`amorphous_xy.s`), which must cover the
  $$2\theta$$ range of `source_xy.s`, with angles in increasing
  order. The background is then the amorphous pattern multiplied by a
  scale factor plus the spline. The amorphous pattern does not need
  to be in the same units as the pattern, and a constant added to
  either of them has no effect other than through the standard
  deviations. By default, the scale factor is determined first, by
  fitting it together with a spline with only four knots (or
  `nknot.i`, if it is lower; with many knots, the spline alone can
  follow the amorphous pattern and the scale factor is not
  determined). Then, the spline with `nknot.i` knots is calculated as
  the background of the pattern minus the scaled amorphous pattern.
  The standard deviations are the same as without AMORPHOUS (square
  root of the intensity of the pattern, or estimated noise with
  NOCOUNTS), so NOCOUNTS is also necessary here if the intensities
  are not counts. The amorphous pattern is assumed to carry much less
  noise than the pattern: if it is noisy, the scale factor is
  underestimated, and it is better to smooth it first. The scale
  factor is written to the output, and it can be given instead with
  the SCALE keyword.

  The minimization is carried out in several steps, starting with
  large standard deviations and reducing them down to their final
  values. The minimization method uses random numbers, so the
  background changes slightly between runs: by much less than the
  noise with the default number of knots in patterns that have
  noise, and by up to a few percent of the noise with many knots (40
  or more), which also take longer. In a calculated (noiseless)
  pattern, the differences between runs are larger relative to the
  (tiny) deviations. Note that the background depends on the number
  of knots: with more knots, the spline follows the lower envelope of
  the pattern more closely.

- The FIT keyword fits the input pattern using a linear
  combination of pseudo-Voigt functions, as described in
  [A. Otero-de-la-Roza, J. Appl. Cryst. 57 (2024) 1401-1414](https://doi.org/10.1107/S1600576724007489).
  The FIT keyword should be applied to diffraction patterns where the
  background has been subtracted (i.e. the output xy file from the
  BACKGROUND keyword). The method implemented in this keyword tries to
  fit a sequence of candidate peaks to the pattern. A point in the
  pattern is considered a candidate peak if its intensity is higher than
  `nadj.i` adjacent points in each direction (`nadj.i` can
  only take values 1 and 2, default: 2). All candidate peaks with
  intensity lower than `ymax_peakdetect.r` are automatically discarded
  (default: median of the profile intensities). In general, it is a good
  idea to examine the input pattern and set the `ymax_peakdetect.r`
  manually to an intensity below which no meaningful peaks (only noise)
  are expected.

  The LAMBDA keyword gives the wavelength with which the pattern was
  measured, in angstrom. If it is used, the pattern is fitted in the
  $$2\theta$$ scale of Cu K-$$\alpha$$ radiation: each angle is
  converted to the angle of the same reflection (same interplanar
  distance) at that wavelength, and the peak positions and widths are
  converted back afterwards. The areas of the peaks are not affected.
  This is necessary for patterns measured with a short wavelength,
  because the fit uses widths appropriate for Cu K-$$\alpha$$ data
  (initial FWHM of 0.1 degrees and the maximum given below), and the
  peaks at, say, 0.16 angstrom are ten times narrower. The points of
  the pattern beyond the highest angle that can be observed with Cu
  K-$$\alpha$$ (interplanar distance below 0.7703 angstrom) are not
  used. Close to that limit, the peaks become very broad in the Cu
  K-$$\alpha$$ scale and can exceed the maximum FWHM, so it is
  better to trim the pattern well before it (for instance, at 10
  degrees for a wavelength of 0.16 angstrom).

  The FWHM of the pseudo-Voigt functions is at most `w.r` (FWHMMAX
  keyword, default: 0.6 degrees; if LAMBDA is used, in degrees of
  $$2\theta$$ for Cu K-$$\alpha$$). The number of components of
  the fit that end up with the maximum FWHM, and the fraction of the
  total area they carry, are written to the output. In a pattern with
  well-resolved peaks, these broad components are usually not
  diffraction peaks but part of the background or of an amorphous
  halo, and the DROPBROAD keyword can be used to leave them out of
  the list of peaks (they are still part of the fitted pattern in
  `<root>_fit.dat`). In a pattern with few points per peak or with
  strongly overlapping peaks, real peaks reach the maximum FWHM too,
  so examine the fitted pattern before using DROPBROAD. In FIT,
  DROPBROAD requires FWHMMAX to be larger than the step of the
  pattern (in the Cu K-$$\alpha$$ scale if LAMBDA is used).

  The FIT keyword writes two files. The `<root>_fit.dat` file contains
  the fitted and the original patterns. It is a good idea to examine
  that the two match after running the fit. The `<root>.peaks` file contains the
  list of peaks and intensities, and can be used as input for [COMPAREVC](#c2-comparevc).
  This allows comparing crystal structures against the powder pattern.
  The file contains the $$2\theta$$ range of the pattern. If the LAMBDA
  and FPOL keywords are used, it also contains the wavelength (in
  angstrom) and the polarization of the radiation (0 = unpolarized,
  0.95 = synchrotron), and COMPARE and COMPAREVC use them by default.
  The name of these files can be changed using the
  [ROOT](/critic2/manual/misc/#c2-root) keyword.

- The REFIT keyword reads an xy file containing a background-clean
  pattern (`source_xy.s`) and a `.peaks` file (`source_peaks.s`) and
  refits the pattern starting from the profile contained in the peaks
  file. This command is useful if the user decides to add or remove
  peaks from the `.peaks` file, perhaps to manually improve the
  agreement with the experimental xy data, perhaps to remove
  spurious peaks, or peaks from the pressure calibrant. This keyword
  generates a new peaks file (`<root>.peaks`) containing the refitted
  linear combination of pseudo-Voigt functions. The wavelength and
  polarization in the input peaks file are copied to the new one,
  unless they are given with LAMBDA and FPOL. The LAMBDA, FWHMMAX and
  DROPBROAD keywords have the same meaning as in FIT; if LAMBDA is not
  given, the wavelength in the peaks file is used. The widths in the
  input peaks file are brought into the allowed range. Note that a
  list written with DROPBROAD does not contain the broad components,
  so refitting it makes the remaining peaks absorb their intensity:
  refit the complete list and use DROPBROAD in the refit instead.
