# Preparation of Single Crystal Data

If you have poor single crystal data then it may be possible to solve
the structure within DASH using the simulated annealing protocol. This
is often successful in cases such as limited hkl ranges from high
pressure cells, or just poorly diffracting crystals which do not give
enough data for direct methods phasing. DASH requires a file containing
the h, k, l, F<sup>2</sup> and(F<sup>2</sup>) values in the SHELX
format and a molecular model. Once the hkl data have been read in, the
structure solution proceeds as for powder diffraction.

-   Select **Preparation of single crystal data** from the first DASH
    Wizard (see The DASH Wizard) and click **Next \>**.

-   Enter the crystal system, space group and unit cell parameters in
    the boxes provided:

<img src="dash-media/image132.png" />

-   Click **Next \>**.

-   This window allows the maximum resolution of the data to be set. In
    most cases the default resolution of 1.75 Å will be appropriate:

<img src="dash-media/image133.png" />

-   Click **Next \>**.

-   Open the file containing the h, k, l, F<sup>2</sup> and
    (F<sup>2</sup>) values. The *.hkl* file is expected to be in SHELX
    format:

<img src="dash-media/image134.png" />

-   There are three options available for processing the data, and in
    most cases it is appropriate to use the default values:

<!-- -->

-   Recalculate ESDs.

-   Discard F<sup>2</sup> lower than 2.0 sigma.

-   Average Friedel related pairs.

<!-- -->

-   Click **Next \>**.

-   Enter the file name of an .sdi file where the information required
    for structure solution will be saved:

<img src="dash-media/image135.png" />

-   This will bring up the *DASH Wizard : Molecular Z-Matrices* window.
    Proceed with entering a molecular model and setting up simulated
    annealing runs as for normal powder data (see Structure Solution).

