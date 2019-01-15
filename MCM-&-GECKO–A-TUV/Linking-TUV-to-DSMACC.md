# Linking TUV to DSMACC

To implement TUV in boxmodels, the programme needs to be transformed into 
a subroutine. The following I/O parameters are used for the subroutine `tuv`:

Input:
- `ro3col` (`REAL(4)`): Ozone column in DU
- `ralbedo` (`REAL(4)`): Albedo (unitless fraction)
- `ralt` (`REAL(4)`): Altitude in m
- `box_temp` (`REAL(4)`): Temperature in K

Output:
- `sza` (`REAL(4)` Array of size `19`): Vector of solar zenith angles, 
  where photolysis rates of TUV are outputted
- `svj_tj` (`REAL(4)` Array of size `kt, kj`): Matrix of photolysis rates
  for every solar zenith angle (of array size `kt`) and reaction (of array size `kj`)
  
Output variables are already defined in `tuv`, but input variables need to be
defined as `REAL` at the beginning of the new subroutine `tuv`. Furthermore,
indices `i` and `j` are needed as `integer` for loops.

Make sure `intrct` is set to `.FALSE.` and `inpfil` is set to the name of
your input file you want to use for the box model runs. In your input file,
make sure `nt` is set to `19`, if used with `DSMACC`.
In the commented list of parameters from the input files, remove comments
for `alsurf`, `o3_tc`, `ralt`, and `ztemp` and set them to `ro3col`, `ralbedo`,
`ralt`, and `box_temp`, respectively.
If you don't want the screen output, comment out print commands in TUV.f.
Comment out section 8, where output is printed to files. Comment out the
printing to the log files, if you don't want that feature.


As the input file is read from the main folder in `DSMACC` rather than from an
INPUTS folder, file paths to `INPUTS` need to be deleted in `rdinp.f`.

In the Makefile, declare your preferred compiler. No compiler is declared in
`DSMACC` as the compiler is set in the main Makefile. Set flags to:

```
FFLAGS = -cpp -fpp -fp-model strict -O3 -no-prec-div -static -xHost
```

Moreover, the option for a second executable name (`mcm`) is removed from the Makefile.

To link the subroutine `tuv` to the model `DSMACC` another routine (`set_up_photol`) is needed that calls
`tuv` and calculates _j_ values with 5 degree intervals of the solar zenith angle.
Another routine for interpolation is needed. In `DSMACC` a cubic spline is used.
These  additional routines are provided at the end of `TUV.f`.

[Back to top](Linking-TUV-to-DSMACC)
