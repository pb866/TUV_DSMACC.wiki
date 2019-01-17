# Add reactions to TUV

In short, 3 steps need to be undertaken to add reactions to TUV:
1. Add subroutines for new species or modify the subroutines for existing species. Reaction routines are in `rxn.f` for the original TUV and `rxn_[chromophore].f` for the respective chromophore classes of the MCM/GECKO-A reactions.
2. Add subroutine calls for new rxn subroutines in `swchem` (for reactions of the original TUV) or `mcmext` (for reactions of the MCM/GECKO-A extension).
3. Modify the TUV input files, so that the reactions are in exactly the same order as in the subroutines and the call order in `swchem`/`mcmext` is respected.

If you are using TUV as part of the box model `DSMACC`, you also 

4. Need to provide `.inc` files that link the TUV reaction numbers to the MCM reaction numbers.

More detail about each step is found below.


## Folder and Data structure

In the MCM/GECKO-A version of TUV, all source code has been moved to a folder `SRC`.
A subfolder `RXN` holds all reaction mechanism related data, you will need to adjust
the mechanism. The main source folder holds all routines related to the calculation
of radiation, geometry, topography, file handling. You should not have to touch the
routines in their under normal circumstances.

To add photolysis reactions you need absorption cross section and quantum yield data.
Add data files (effective quantum yields or simpler estimates don't rely on data files)
to the folder `DATAJ1`. It is good practice to have different folders for different
chromophores. MCM related data is stored in subfolder `MCMext` with further folders
for the different compound classes.

Data from the input files needs to be loaded into TUV in the rxn subroutines.
In the MCM/GECKO-A version original routines are kept in `SRC/RXN/rxn.f`. Extensions
for MCM/GECKO-A are added to new `rxn_[chromophore].f` files for each chromophore type.
Argument of the reaction subroutines are not varied for easier adaption to inexperienced
developers even if that means that unused variables are handed over. However that way,
all necessary variables are readily available should new data become available and
one wishes to add, e.g., pressure or temperature dependencies.


## The reaction routines

### General structure
Each reaction routine consists of a header with references to the data and comments
about important I/O variables and a section with variable declarations.
In a next step, reaction strings (or labels) for all reactions in the current routine
are defined and the counter `j` for each reaction label is increased by `1`.

### Choices for input data
You can add several choices for input data, which are selected using integers `mabs`
and `myld` as switches for absorption cross sections and quantum yields, respectively.
In the MCM/GECKO-A version, additional information about usage of cross section and
quantum yield data is printed to the protocol files. This is performed by subroutine
`set_option`.

Choices are defined individually for every reactions but sets can also be chosen globally
as defined in the `params` file.
A new parameter `vers` is introduced in `params` with the options:
- `0`: All choices are made individually in the rxn subroutines
- `1`: The original TUV default options are chosen
- `2`: The MCM/GECKO-A default options are chosen

All choices have to be set in the rxn subroutines through function `set_option` as follows:

```f77
      INTEGER mabs, myld, xsvers(3), qyvers(3)
      CHARACTER(llog) :: logmsg(nlog)
      CHARACTER(lspc) :: spc


!**************** i-C3H7CHO photolysis *************************

! Setting photolysis index and cross section/quantum yield options
! only Norish type I for i-C3H7CHO!
      j = j+1
      jlabel(j) = 'i-C3H7CHO -> i-C3H7 + CHO'

! cross section options
      spc = "i-C3H7CHO"
      xsvers = (/1, 2, 2/) ! options for vers = 1/2/0 (TUV/MCM&GECKO-A/individual)
      logmsg(1) = "from Martinez et al. 1992"
      logmsg(2) = "from IUPAC"
      CALL set_option(2,spc,"abs",logmsg,xsvers,mabs)

! quantum yield options
      qyvers = (/1, 4, 4/) ! options for vers = 1/2/0 (TUV/MCM&GECKO-A/individual)
      logmsg(1) = "from Desai et al. 1986"
      logmsg(2) = "from Calvert book, opt. 1"
      logmsg(3) = "from Calvert book, opt. 2"
      logmsg(4) = "from IUPAC"
      CALL set_option(4,spc,"yld",logmsg,qyvers,myld)
```

Define variables `mabs`/`myld` for absorption cross section and quantum yield
options as integers. Use integers `1` to n to address file reading with if
conditions in the routine. Define character `logmsg` of length `nlog` and `spc`
of length `lspc` in the header. In the routine define species to something
noticable, ideally the same string as used in the reaction string.
For every cross section and quantum yield option, define a string referencing
the source of the data. If you use `mabs` and `myld` options and they are
from identical source, you only need to define log messages once, if you
keep the order the same.
Log messages will be auto-completed to:

```
"<spc> <cross sections/quantum yields> <logmsg>."
```

To set the cross section or quantum yield options, you need to define
`xsvers`/`qyvers` as an array of 3 integers.
The first number is the default TUV option, the second the default MCM/GECKO-A
option, the third is a free choice.
Call subroutine `set_option`, where the first argument is the number of options,
the second you species name, the third a keyword for the parameter you want to
vary, and then your log messages, the array with the options for eachs set, and
the actual switch parameter. The following options are available:

- `"abs"` with switch `mabs` for absorption cross sections
- `"yld"` with switch `myld` for quantum yields
- `"que"` with switch `mpress` for quenching
- `"prd"` with switch `mprod` for product distributions


### Reading in data

After the definitions of variables, reactions and input choices, cross section
and quantum yield needs to be read in.

```f77
      OPEN(UNIT=kin,FILE='DATAJ1/MCMext/ALD/i_butyraldehyde_R.prn',
     $     STATUS='old')
      do i = 1, 3
         read(kin,*)
      enddo

      n = 101
      DO i = 1, n
         READ(kin,*) x1(i), y1(i)
         y1(i) = y1(i) * 1E-20
      ENDDO
      CLOSE(kin)
```

Open the text file, read away the header in a first loop, then define the number
of data points and read in the data and close the input file. You may want to
convert units of your data as in the above example. Also make sure that the
data points `n` do not exceed the array size defined by parameter `kdata`.
Leave at least room for four additional data points, which are needed for
remapping data to the TUV grid.


### Remap data onto TUV grid

This is performed in a next step. After all cross sections from the various options
are read in, data has to be remapped on the TUV grid. Therefore, TUV previously used to
add 4 points to your data: 1 at 0, one directly before the smallest and after the
largest value using machine precision, and at the largest value of the machine.
Then a spine is used to remap the data onto the TUV grid and errors are thrown for
incompatible data. Those routines are now combined in the subroutine `interpol` to
avoid repetitive source code.

![function interpol](FIG/interpol.jpg)

Interpol takes the following arguments in the given order:
- x values as vector of size `kdata`
- y values as vector of size `kdata`
- `kdata` as array size (maximum number of data points)
- `n`: actual number of data points
- `nw`: number of wavelength grid points
- `wl`: vector of lower limits of wavelength intervals in working wavelength grid
- `jlabel(j)` used to address the current reaction in any error messages
- lower value outside the measured range
- upper value outside the measured range
- return value with remapped y data

After cross sections, quantum yields are assigned. The can either be read in from a
data file, a constant value can be assigned for one or more channel, parameterisations
can be used or linear interpolations between measurements at different wavelength.
Checkout some rxn subroutines to see examples.
More complex expressions might also add temperature or pressure dependencies to
cross sections, quantum yields and/or product distributions.


### Calculate product of absorption cross sections and quantum yields

In a final step, data are combined and saved in a array. Therefore, TUV loops over
the wavelength grid in an outer loop and all height levels in an inner loop to
calculate the product of `xs*qy`. For more complex data, further wavelength- or
pressure-/temperature-dependent calculations can be performed in this loop
(checkout rxn routines).

```f77
! combine
      DO iw = 1, nw - 1
         sig = yg (iw)
         qy  = yg1(iw)
         DO i = 1, nz
            sq(j  ,i,iw) = sig * qy
         ENDDO
      ENDDO
```


## Make function calls

The rxn files `rxn_<...>.f` only deal with the calculations of the product of `xs*qy`,
the actual calls of the functions are handled elsewhere. All files part of the original
TUV are called from subroutine `swchem` in SRC/RXN/swchem.f. Additional data for
MCM/GECKO-A are called from `mcmext` in SRC/RXN/mcmext.f. Both routines are call
in the main programme in TUV.f.  
In both files, you determine in which order reactions are handled, which determines the
order, they are listed in the input files for TUV. First the original TUV files are
called and then the MCM/GECKO-A extension.


## Input files

Input files consist of a header, where the conditions of the model runs are set
as well as calculation methods, and certain grids.
Further names of the I/O files, and what data you want to output and for what
geographic position (lat/lon/altitude) can be specified. You can also choose,
whether you want to loop over time or solar zenith angles in your model run.
See the original TUV README for more help.

In a next section, weighting functions can be set as explained int the original
TUV README. Finally, reactions can be set for output in the last section.
The first character of each line is a flag, whether output is written to a text file,
if set to `T` or the output is ignored, if `F`. The next 3 digits are continous
reactions numbers followed by a space and the reaction label that is used for output.
It can be different from the labels in the rxn routines, but it is good practice to
keep it the same.

Reactions have to be listed in the order subroutines are called and reaction channels
are listed in each subroutine. As the format is very stiff, this process is prone to
errors and you can easily map the reactions to the wrong _j_ values without noticing.
Therefore, TUV input files in the inputs can now be auto-generated with the
[TUVtools](https://github.com/wacl-york/TUVtools.git). See [TUVtools](https://github.com/wacl-york/TUVtools.git) README for help.

[Back to top](Add-reactions-to-TUV)
