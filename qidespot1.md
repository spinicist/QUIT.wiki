# qidespot1

This program implements the classic Driven Equilibrium Single-Pulse Observation of T1 (DESPOT1) algorithm, also known as the Variable Flip-Angle (VFA) method in the literature. This is a fast way to measure longitudinal relaxation using a spoiled steady-state sequence, which is know by a different name by every scanner manufacturer just to be helpful. On GE, it's SPoiled Gradient Recalled echo (SPGR), on Siemens it's Fast Low-Angle SHot (FLASH) and on Phillips the sequence is Fast Field Echo (FFE).

## Usage

	Usage is: despot1 [options] spgr_input 
	Options:
		--help, -h        : Print this message
		--verbose, -v     : Print more information
		--no-prompt, -n   : Suppress input prompts
		--out, -o path    : Add a prefix to the output filenames
		--mask, -m file   : Mask input with specified file
		--B1, -b file     : B1 Map file (ratio)
		--thresh, -t n    : Threshold maps at PD < n
		--clamp, -c n     : Clamp T1 between 0 and n
		--algo, -a l      : LLS algorithm (default)
		           w      : WLLS algorithm
		           n      : NLLS (Levenberg-Marquardt)
		--its, -i N       : Max iterations for WLLS/NLLS (default 15)
		--resids, -r      : Write out per flip-angle residuals
		--threads, -T N   : Use N threads (default=hardware limit)

## Input

The input file should consist of a single nifti file containing at least 2 volumes, each acquired with a different flip-angle.

When the program runs, it will prompt you to enter the flip-angles corresponding to each volume and the TR used. You can put these in a text file and use the Unix redirection operator (<) to simplify use.

## Outputs

* D1_T1.nii - the T1 map
* D1_PD.nii - the Proton Density, also called M_0 in the literature

Both files can have a changed prefix with the -o option.

## Important Options
### --algo, -a

This specifies which precise algorithm to use. There are 3 choices, classic linear least-squares (LLS), weighted linear least-squares (WLLS), and non-linear least-squares (NLLS). See [Chang et al](http://dx.doi.org/10.1002/mrm.21669) for a full discussion of the differences.

If you only have 2 flip-angles then LLS is the only meaningful choice. The other 2 choices should produce better (less noisy, more accurate) T1 maps when you have more input flip-angles. WLLS is faster than NLLS for the same number of iterations. However, modern processors are sufficiently powerful that the difference is bearable. Hence NLLS is recommended for the highest possible quality.

## Example

See the [example script](https://github.com/spinicist/QUIT/blob/master/Scripts/example_mcd_b1.sh) for mcdespot processing. The first step is processing a T1 map from the multi-component data.