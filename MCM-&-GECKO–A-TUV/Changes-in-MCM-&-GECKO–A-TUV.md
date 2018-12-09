# Changes in the MCM/GECKO-A version of TUV 5.2

Latest release: 5.2.2-RC1

## New folder structure

Source code has been moved to a folder `SRC`. All reaction mechanism related files
have been moved to a subfolder `SRC/RXN`. This includes the file with the TUV reaction
routines `rxn.f` and the subroutine calls `swchem.f` as well as new files with reaction
routines and function calls from the MCM/GECKO-A extension. The `Makefile` has
been adjusted accordingly.

## Changes to the work flow

By default, TUV is now used in the non-interactive mode. You can specify the scenario
from the input file with an argument calling:
```bash
./tuv MCM4
```
If no argument is passed on to TUV, `MCM4` is used by default, if `vers = 2`, `TUV`
is used as default for `vers = 1`, otherwise `usrinp` is used.

Log messages have been revised. Log files are now called the same as the output
files and absorption cross section and quantum yield choices are mentioned in the
log file.

A new `make` option is introduced: `make mcm`, which does the same as make, but the
name of the executable is changes to `tuvmcm`. This lets you make two different
executables of TUV with different options, e.g. `tuv` with the standard tuv options
`vers = 1`, and `tuvmcm` with the standard MCM/GECKO-A options `vers = 2`.  
Now you can run tuv with both sets  more easily and compare results.


## New global options

New switches have been introduced to params. A parameter `vers` lets you choose
between different sets of cross section and quantum yield options:
- `0`: individual choices by user as set in each reaction file
- `1`: TUV default options (please don't change in reaction routines)
- `2`: MCM/GECKO-A default options (please don't change in reaction routines)

Another switch `swOH` has been introduced for estimates of quantum yields of
OH-substituted aldehydes:
- `0`: use estimate of unsubstituted aldehyde
- `1`: use glycolaldehyde estimate `qyOH = 0.75` (set in params as well)

New parameters for the number/size of log messages and size of reaction labels labels
are introduced. Arrays for time and wavelength have been increased.


## Update and extension of all absorption cross section and quantum yield data of organic compounds

All cross section and quantum yield data of organic compounds have been updated.
For many reactions quenching was added or updated. Generic reactions to estimate
the photolysis rates of organic compounds not measured, were added according to
MCM/GECKO-A photolysis protocol.

New data files were added to `DATAJ1`. For already existing reactions, the existing
subfolders were used. New data was added to folder `MCMext` with subfolder for each
chromophore type.
Moreover, existing reactions were amended and updated in `rxn.f` and `swchem.f`. For
new subroutines, new files have been created `rxn_[chromophore].f` for every chromophore
type. The new functions are called from routine `mcmext` in `mcmext.f`, which is
directly called after `swchem` in the main routine in `TUV.f`.


## Code improvements

- Adjustments to folder paths to new folder structure in all code
- Adjustment to array size parameters due to new definitions in `params`
- remove unnecessary `dum` variables used to read in columns in input files,
  which are ignored (not needed, if columns are at the end of the file)
- remove unnecessary `idum` variables to readin data as integers and then convert
  to real, instead read variables directly as `REAL(4)`
- Add missing `implicit none` statements to several functions and subroutines
- In `la_srb.f` and `rtrans.f`, remove tabs with spaces to make more robust for different compilers
- Remove declarations of unused variables
  - `tol` in function `gridz` in `grids.f`
  - `finame` in `chkval` in `rdinp.f`
  - `iw` in `o3_rei`, `o3_wmo`, `o3_jpl`, `o3_mol`, and `o3_bas` in `rdxs.f`
  - `iz` in `no2xs_har` in `rdxs.f`
  - `y3(kdata)` in `no2xs_jpl94` in `rdxs.f`
  - `y3(kdata)` and `n2` in `no2xs_jpl06b` in `rdxs.f`
  - `irrad` in `rtlink` in `rtrans.f`
  - `COMPAR`, `LEV`, `PLKAVG` in `PSNDO` in `rtrans.f`
  - `Cray` in `ErrMsg` in `rtrans.f`
  - `is` and `ij`in `outpt1` in `savout.f`
  - `cldold` and `scale` in `setcld` in `setcld.f`
  - `sno2` in `setno2` in `setno2.f`
  - `i` and `dzs` in `setsnw` in `setsnw.f`
  - `y2(kdata)`, `y3(kdata)`, `a1`, `a2`, `dum`, and `idum` in `rdice_acff` in `setsnw.f`
  - `sum` in `swbiol` in `swbiol.f`
  - `idum`, `em`, `a`, `b`, and `c` in `swphys` in `swphys.f`
  - `cd(kdata)` in `vpair` in `vpair.f`
  - `ut` in `tuv` in `TUV.f`
- In `numer.f`, new subroutines `interpol` and `intermat` for linear interpolation
  of vectors and matrices; `interpol` makes variable `ierr` obsolete
- new function `set_option` in `options.f`
  ([see "Add reactions to TUV"](Add-reactions-to-TUV#remap-data-onto-tuv-grid))
- In subroutine `rdinp` in `rdinp.f`, replace subroutine `atrim` with intrinsic
  fortran routines `adjustl`, `adjustr`, and `trim`; makes `nlen` and `tmpfil` obsolete
- In `rdinp`, additional screen print on the use of `nmj`.
- In `savout.f`, change character length of `finame`/`outfil` from `6` to `20` and save
  folder path and file extension directly in the variable
- In `tuv`, new variables `rnm`, `logfile`, `data`, `time`, `zone`, `tval` for revised
  handling of log files; call `DATE_AND_TIME` and print timestamp to log file;
  rename `tuvlog.txt` to `.log` file with the same name as the output file at the end
  of `tuv`
- In `tuv`, use non-interactive mode as default with a new system argument for the file name;
  default file names depend on parameter `vers` from `params`:
  - `0` – `usrinp`
  - `1` – `TUV`
  - `2` – `MCM4`
- In `tuv`, call `mcmext` after `swchem` with additional reactions for MCM/GECKO-A
- Print total number of reactions to screen in `tuv`
- Insert explicit conversions from double to single precision to make developers
  aware of the change in precision
  - `ro2` and `rm` in `lymana` in `la_srb.f`
  - `C` in `chebev` in `la_srb.f`
  - `DEC`, `RPD`, `HA`, `TWOPI`, `REFRAC`, `MNANOM`, and `PI` in `SUNAE` in `orbit.f`
  - `SGN`, `DISCRI`, `W`, `EVALD`, and `EVECD` in `ASYMTX` in `rtrans.f`
  - `X`, `TWO`, `TMP`, `EN`, `PM2`, and `PROD` in `QGAUSN` in `rtrans.f`
  - `dsj` and `dhj` in `sphers` in `sphers.f`
- Explicit conversion to integer of `WKD( I )` in `ASYMTX` in `rtrans.f`
- Remove conversion to `FLOAT` for index `i` in `gridw` in `grids.f` as `wn` is of type `integer`


## Bug fixes of the original TUV version

- Include TUV 5.3.2 fix using `dumexp` in subroutine `qyacet` in `qys.f`
  to prevent exponent overflow in rare cases
- Change upper boundery for quantum yield in `qyacet` in `qys.f` from `.LT. 327`
  to `.LE. 327.5` as in the original publication
- In `rdinp`, in conditions for default files 1 - 5 (` IF(inpfil(1:1) .EQ. '1') inpfil = 'defin1'`),
  remove the `(1:1)` in all statements, this allows to select the default files 1 - 5
  only, if the input is a `1` to `5` and allows other input files to start with a number.
  Otherwise, the would have been overruled by one of the default options, if they
  started with a number ≤ 5.
- To select `usrinp` as default output file in `rdinp`, remove the `(1:1)` statement
  in `IF (savfil(1:1) .EQ. '1') savfil = 'usrinp'` to allow other output files to start
  with `1`.
- Transform `ANGCOS` in `PSNDO` in `rtrans.f` from a real to a real array of length 1 `ANGCOS(1)`
