# qidespot2

This program implements the classic Driven Equilibrium Single-Pulse Observation of T2 ([DESPOT2](http://dx.doi.org/10.1002/mrm.10407)) algorithm. This is a fast way to measure transverse relaxation using a balanced steady-state sequence, which is know by many different names, e.g. balanced Steady-State Free Precession (bSSFP, literature name), FIESTA (GE, can't remember the acronym), true FISP (Siemens, I think) or balanced Fast Field Echo (bFFE, Phillips). However, due to the banding artefacts that are inherent in bSSFP acquisitions at high-field this method is not recommended. You should use qidespot2fm instead.

## Usage

Usage is: despot2 [options] T1_map ssfp_file

	 Options:
		--help, -h        : Print this message.
		--verbose, -v     : Print slice processing times.
		--no-prompt, -n   : Suppress input prompts.
		--mask, -m file   : Mask input with specified file.
		--out, -o path    : Add a prefix to the output filenames.
		--B1 file         : B1 Map file.
		--thresh, -t n    : Threshold maps at PD < n
		--clamp, -c n     : Clamp T2 between 0 and n
		--algo, -a l      : LLS algorithm (default)
		           w      : WLLS algorithm
	        	   n      : NLLS (Levenberg-Marquardt)
		--its, -i N       : Max iterations for WLLS / NLLS (default 10)
		--resids, -r      : Write out per flip-angle residuals
		--threads, -T N   : Use N threads (default=hardware limit)
		--elliptical, -e  : Input is band-free elliptical data.

## Input

The first input file is a T1 map measured by another technique, e.g. [[qidespot1]]. The second input file is a bSSFP acquisition at several flip-angles, each with the SAME phase-increment.

When the program runs, it will prompt you to enter the flip-angles corresponding to each volume and the TR used. You can put these in a text file and use the Unix redirection operator (<) to simplify use.

## Outputs

* D2_T2.nii - the T2 map
* D2_PD.nii - the Proton Density, also called M_0 in the literature

Both files can have a changed prefix with the -o option.

## Important Options
### --algo, -a

This specifies which precise algorithm to use. There are 3 choices, classic linear least-squares (LLS), weighted linear least-squares (WLLS), and non-linear least-squares (NLLS). See [Chang et al](http://dx.doi.org/10.1002/mrm.21669) for a full discussion of the differences.

If you only have 2 flip-angles then LLS is the only meaningful choice. The other 2 choices should produce better (less noisy, more accurate) T1 maps when you have more input flip-angles. WLLS is faster than NLLS for the same number of iterations. However, modern processors are sufficiently powerful that the difference is bearable. Hence NLLS is recommended for the highest possible quality.

## Example

There is no example for qidespot2 as it is only maintained for historical interest at this point.