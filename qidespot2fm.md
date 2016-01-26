# qidespot2fm

This program implements a version of Deoni's DESPOT2 with Full Modelling (DESPOT2-FM) method for mapping T2 and B0 inhomogeneity (here measured as an offset frequency, f0). For input it requires a T1 map, probably from DESPOT1, and a balanced Steady-State Free Precession (bSSFP) acquisition with at least 2 flip-angles and 2 phase increments (minimum 4 volumes altogether). Deoni originally used a Stochastic Region Contraction (SRC) method for the fitting, this has been replaced with either Levenberg-Marquardt (LM) or BFGS fitting, which is significantly faster and stable enough to also fit for Proton Density (PD).

## Usage

	Usage is: qidespot2fm [options] T1_map ssfp_file
	Options:
	    --help, -h        : Print this message
	    --verbose, -v     : Print slice processing times
	    --no-prompt, -n   : Suppress input prompts
	    --mask, -m file   : Mask input with specified file
	    --out, -o path    : Add a prefix to the output filenames
	    --B1, -b file     : B1 Map file (ratio)
	    --algo, -a l      : Use 2-step LM algorithm
	               b      : Use BFGS algorithm (default)
	    --complex, -x     : Fit to complex data
	    --start, -s N     : Start processing from slice N
	    --stop, -p  N     : Stop processing at slice N
	    --flip, -F        : Data order is phase, then flip-angle (default opposite)
	    --finite          : Use finite pulse length correction
	    --resids, -r      : Write out per flip-angle residuals
	    --threads, -T N   : Use N threads (default=hardware limit)

## Input

There are two input files. The first must be a T1 map, most likely from DESPOT1. The second must be a bSSFP acquisition with the same dimensions as the T1 map. It must contain images acquired with at least 2 different phase increments (also called phase-cycling patterns, but that's a mouthful), and at least 2 flip-angles acquired for each phase increment. The different phase increments shift the position of the bSSFP banding artefacts so that there is always signal in each voxel for at least one increment, which allows the fitting to succeed.

When the program runs, it will prompt you to enter the bSSFP acquisition parameters followed by the IR-SPGR parameters. You can put these in a text file and use the Unix redirection operator (<) to simplify use.

* Important note: Most protocols acquire all the bSSFP data in the following order: first collect all the flip-angles at one phase increment value, then collect all the flip-angles at the next phase increment value, then the next phase increment, etc. If you have used the opposite order (i.e. all phase increments at one flip-angle, then the next flip-angle), use the -F switch. Any other data order you must manually re-order your bSSFP file to match either of these two.
* Important note 2: The volumes of the bSSFP should ideally be linearly registered to account for inter-volume motion. How best to do this is an open problem - the shift in the band positions can confuse registration algorithms (e.g. flirt).

## Outputs

* FM_T2.nii - the T2 map
* FM_PD.nii - the apparent Proton Density, also called M_0 in the literature
* FM_f0.nii - the estimated off-resonance (frequency offset) value in Hertz. Strictly should be Δf0, but I'm not brave enough to try a UTF-8 character in a C++ filename.

Output files can have a changed prefix with the -o option.

## Important Options

### --algo, -a

Choose either the Levenberg-Marquardt or BFGS fitting algorithms. LM is faster, but unbounded so can produce nonsense values. BFGS has simple bounds - T2 must be between TR and the T1 value in each voxel, f0 must be between sensible limits (determined by the TR and particular phase increments chosen), PD cannot be negative. BFGS seems to be more stable so is chosen by default.

### --flip, -F

Use this if your bSSFP data has been acquired with flip-angles iterated over first, then phase increments. The default is the opposite (flip-angles first, then phase increments).

### --finite

Use a signal equation that includes the length of the RF pulse. Very slow.

## Example

See the [example script](https://github.com/spinicist/QUIT/blob/master/Scripts/example_mcd_hifi.sh) for mcdespot processing. The second step is processing T2 and f0 maps with qidespot2fm.