# Preliminary Inspection of Profile

Unfortunately, it is not possible to guess whether a structure will
solve just by looking at the diffraction data. However, a preliminary
visual inspection of the data is always worthwhile, as it may give clues
about possible problems. Things to look out for are:

-   Signal-to-noise ratio (see Signal-to-Noise Ratio).

-   ESDs (see Initial Assessment of ESDs).

-   Background shape (see Initial Assessment of Background Shape).

-   Peak shapes (see Initial Assessment of Peak Shapes).

-   Balance of peak intensities (see Patterns Dominated by a Few Strong
    Peaks) and (see Flattened Peak Tops).

-   Useful 2θ range (see Initial Assessment of Useful 2θ Range).

## How to Use the Interface to Inspect a Profile

When you input a diffraction data file to DASH, the default display is
of the complete data set, over the full range of 2θ. There are several
methods for examining chosen areas of the data set.

### How to Zoom in to a Chosen Area

-   The simplest way to zoom is to use the left mouse button; ensure
    that you are in Zoom mode (this is the default mode) by selecting
    **Default** from the **Mode** menu, or depressing the icon on the
    menu bar.

-   Click and hold the left mouse button and drag out a rectangle around
    the area that you want to zoom in on.

-   To zoom out, simply select the **Home** key on the keyboard. This
    example shows the effect of zooming in on two peaks that lie just
    either size of 10° 2θ. You will see that DASH plots both the
    intensity and the error bars.

<img src="dash-media/image31.png" />

-   A useful keyboard short-cut for zooming in on the 2θ axis is to
    select **Shift -**↑. Selecting **Shift -**↓ will zoom out on the 2θ
    axis.

-   A useful command to re-scale the intensity axis to the maximum peak
    height in the selected range is to select **Ctrl -** ↑.

### How to Zoom Out to the Full Data Set

To zoom out and display the full data set, simply select the **Home**
key on the keyboard.

### How to Move the View Window Left/Right or Up/Down

You can use the left and right cursor keys to move up left or right
through the data in 2θ, (the horizontal axis). Selecting the **Shift**
key in conjunction with the left or right cursor keys allows the same
movement, but with a smaller step size. The up and down cursor keys
allow you to move the window up and down in the intensity range (the
vertical axis).

## Signal-to-Noise Ratio

-   How easy is it to distinguish the Bragg peaks from the background?
    Obviously, the noisier the data, the less certain we can be of
    obtaining a definitive crystal structure.

-   The following examples should help give you some idea of what
    *good*, *average* and *poor* quality diffraction patterns look like:

### Example of a Good Profile

This is synchrotron data from a nicely crystalline sample, with an
incident wavelength of 0.6 Å. The background is low and the
peak-to-background ratio is excellent, even at high angles. Individual
ESDs of each point (displayed as vertical bars) are relatively small,
showing that data have been collected for a sufficiently long time:

<img src="dash-media/image32.png" />

<img src="dash-media/image33.png" />

<img src="dash-media/image34.png" />

### Example of an Average Profile

This is laboratory data (1.7889 Å wavelength) for a nicely crystalline
sample (data by permission of Dr. L. Smrcok). The background counts are
higher and the profile generally noisier than the example synchrotron
pattern, but the background-to-noise ratio is still reasonable. The
profile is significantly worse than the synchrotron example at high
angle, but peaks are still sufficiently well-defined to produce useful
information for structure solution:

<img src="dash-media/image35.png" />

<img src="dash-media/image36.png" />

<img src="dash-media/image37.png" />

### Example of a Poor Profile

This is laboratory data (1.54056 Å wavelength) for a rather poorly
crystalline sample (data by permission of Dr. J. P. Attfield), the peaks
are fairly broad and background is high, with little diffracted
intensity beyond about 25<sup>o</sup>:

<img src="dash-media/image38.png" />

<img src="dash-media/image39.png" />

<img src="dash-media/image40.png" />

*Note:* The above data were actually sufficient to solve a problem
involving 7 variable torsion angles. Remember that weak peaks, provided
that they are sufficiently well determined, are just as powerful a
constraint on the solution as strong peaks.

## Initial Assessment of ESDs

-   The error bars on the data points should look similar to those shown
    in the example profiles. If they look significantly bigger, then
    there could be a problem with the ESDs.

-   If you have been given a data set and you suspect that the ESDs are
    incorrect, then you can always replace them with the square roots of
    the counts, or delete them from the input file and let DASH
    calculate them.

## Initial Assessment of Background Shape

-   Backgrounds may be largely flat, sloping, or rising-and-falling, as
    illustrated in the example profiles.

-   During data input, a Monte Carlo background estimation routine gives
    you the chance to fit and remove the background. You should normally
    use this background removal option.

-   During Pawley fitting, a second order polynomial is then sufficient
    to represent the background. If you did not take the background
    subtraction option, then a higher order polynomial will be used. The
    more complex the background, the more terms might have to be used in
    this polynomial.

## Initial Assessment of Peak Shapes

DASH is able to fit the majority of peak shapes that you will encounter
in diffraction from organic compounds, including asymmetry at low angles
due to axial divergence.

Asymmetry due to axial divergence at low angle:

<img src="dash-media/image41.png" />

Symmetric peaks at moderate resolution:

<img src="dash-media/image42.png" />

-   When visually assessing a diffraction pattern, it is useful to
    remember that, at low angles, peaks appear broadened by asymmetry.
    At high angles, peaks begin to overlap. Thus, it is probably best to
    assess the overall peak sharpness from the low to mid-range section
    of the diffraction pattern, where the probability of diffraction
    peaks being the result of individual Bragg reflections is much
    higher than at high angle.

-   Sharp diffraction peaks are obviously preferable, because the
    sharper the peaks, the less overlap there will be between adjacent
    peaks in the pattern.

-   The most obvious reason for broad peaks in a diffraction pattern is
    that the compound under study possesses intrinsically broad peaks.
    Frequently, recrystallisation of the sample can improve matters, but
    normally we are stuck with the sample *as-is* and must accept the
    broader peaks.

-   It is always possible that peaks that appear broad are actually
    doublets (i.e. closely spaced pairs of peaks).

-   If any of the peaks are noticeably sharper than the others, this can
    indicate *hkl*-dependent line broadening (i.e. some classes of
    reflections are sharper than others). If only relatively few
    reflections are affected and the broadening is not excessive, this
    will not preclude structure solution.

## Patterns Dominated by a Few Strong Peaks

If your diffraction pattern is dominated by just a few very strong
peaks, the following possibilities exist:

-   The distribution of intensities may be correct. For example, this
    type of pattern will result if a planar molecule is lying so that
    the bulk of its scattering power is concentrated within a few *hkl*
    planes.

-   Weak peaks, provided that they are sufficiently well determined, are
    just as powerful a constraint on the structure solution as strong
    peaks.

-   The distribution of intensities may be indicative of preferred
    orientation, i.e. the crystallites in the powder sample were not
    randomly oriented with respect to the incident radiation, but tended
    to be aligned along a certain direction. Preferred orientation is
    not usually a big problem if transmission capillary data has been
    collected. Whilst, in principle, the direction and extent of
    preferred orientation within the sample can be determined as part of
    the structure solution process, in the current version of DASH only
    the extent of the preferred orientation can be optimised during the
    simulated annealing.

-   In rare cases, a large peak may turn out to be an instrumental
    artefact, e.g. a *spike* in the detector electronics. Such *rogue*
    points can normally be edited out by hand.

## Flattened Peak Tops

If strong peaks in your diffraction pattern appear to have flattened
tops, it is likely that the detector has been saturated during the data
collection. If the flattening has seriously truncated the height of the
peak, you will not be able to obtain an accurate intensity value for the
peak during Pawley fitting.

## Initial Assessment of Useful 2θ Range

-   A simple rule of thumb for assessing the useful data range obtained
    in a powder diffraction experiment is to take all the data from the
    lowest 2θ value to the highest value at which Bragg peaks are still
    clearly discernible from the background.

-   There is little point in including data in the Pawley refinement
    that is above the useful range; it will merely slow the refinement
    down without adding useful information. In extreme cases, it may
    actually hinder structure solution, as unreliable information has
    been introduced into the problem.

-   Structure solution does not normally require as much data as
    structure refinement. Diffraction data up to 1.5 Å resolution are
    normally sufficient for a successful structure solution, though in
    many cases, data to 2.0 Å or even lower resolution will suffice.

-   DASH will handle up to a total of around 600 refinable intensities
    during the Pawley fitting process.

