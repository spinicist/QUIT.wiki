# qidespot1hifi

This program implements Deoni's DESPOT1 with Highspeed Incorporation of Field Inhomogeneities (DESPOT1-HIFI), a combined T1 and B1 mapping technique. For input it requires a spoiled gradient echo (SPGR) acquisition with at least 2 flip-angles and a separate inversion-recovery spoiled gradient echo (IR-SPGR) with matched imaging parameters (TR and TE).

## Usage

	Usage is: despot1hifi [options] spgr_input ir-spgr_input
	Options:
		--help, -h        : Print this message
		--verbose, -v     : Print more information
		--no-prompt, -n   : Suppress input prompts
		--mprage, -M      : Use a generic MP-RAGE sequence, not GE IR-SPGR
		--out, -o path    : Add a prefix to the output filenames
		--mask, -m file   : Mask input with specified file
		--thresh, -t n    : Threshold maps at PD < n
		--clamp, -c n     : Clamp T1 between 0 and n
		--its, -i N       : Max iterations for NLLS (default 4)
		--resids, -r      : Write out per flip-angle residuals
		--threads, -T N   : Use N threads (default=hardware limit)

## Input

There are two input files. The first must be an SPGR image containing at least 2 volumes, each acquired with a different flip-angle. The second must be the IR-SPGR image containing at least IR time (note that appears to be no advantage to acquiring more than one IR time, but the code does support it if you wish to try).

When the program runs, it will prompt you to enter the SPGR acquisition parameters followed by the IR-SPGR parameters. You can put these in a text file and use the Unix redirection operator (<) to simplify use.

* Important note: DESPOT1-HIFI was developed on GE scanners and requires the number of Spatial Locations (SLOCs, sane people would call this slices or the 2nd phase encode direction) as one of the input parameters. This must be as entered on the console. The GE recon drops 4 slices, so this number is most probably the Z-dimension of your raw IR-SPGR image + 4.
* Important note 2: The input SPGR and IR-SPGR images must have the same dimensions. This likely means you will have to resample the IR-SPGR image as many protocols acquire it at lower resolution to save time. Do not use the resampled image dimensions to work out the number of SLOCs (see important note 1).

## Outputs

* HIFI_T1.nii - the T1 map
* HIFI_PD.nii - the Proton Density, also called M_0 in the literature
* HIFI_B1.nii - the estimated B1 (transmit RF field inhomogeneity) map, expressed as a fraction of the nominal field (i.e. values higher than 1 indicate the scanner will apply a higher flip-angle than desired in a voxel, and values lower than 1 indicate the scanner lower flip-angles).

Output files can have a changed prefix with the -o option.

## Important Options

### --mprage, -M

The IR-SPGR sequence on a GE scanner is equivalent to the MP-RAGE sequence on most other scanners, except that there is no post-imaging delay time. If you used a non-GE scanner with a delay time after the acquisition block, this option will let you specify this in the input.

## Example

See the [example script](https://github.com/spinicist/QUIT/blob/master/Scripts/example_mcd_hifi.sh) for mcdespot processing. The first step is processing T1 and B1 maps with qidespot1hifi.