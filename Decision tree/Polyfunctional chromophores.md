# Protocol rules for compounds with polyfunctional chromophores

In the MCM/GECKO-A photolysis protocol, chromophores are ranked according to their
bond strenths (bond dissociation enthalpy or energy, BDE) as shown in the table
below. If a species bears several chromophores of different type, only the chromophore
with the lowest rank determines the products of the photolysis reaction. Criegee
radicals have been given the lowest rank `1` to avoid triradical formation, which
would crash GECKO-A. All other chromophores are ranked by their BDE.

Compounds with multiple chromophores of the same kind follow the rules defined on
the protocol pages for the respective chromophore type and don't fall under the rules for
compounds with polyfunctional chromophores.

All chromophores contribute with their absorption cross sections to the overall
_j_ value, but quantum yields are applied only to the product-determining chromophore
with the lowest rank.

This is realised in the generator by summing up individual j values for each chromophore.
If quantum yields differ from unity, pressure- and temperature-dependent quantum yields
are re-calculated using a quantum yield of 1 for non-product-determining _j_ values.
For effective quantum yields, scaling factors are applied to the _j_ values in the
[photolysis list](https://bitbucket.org/pb866/kpp/src/2622b434f81dfd00f74969005cfa01b82de42a94/Manual/PHOTlist.pdf?at=master&fileviewer=file-view-default)
for single chromophores or multiple chromophores of the same type, and unscaled
_j_ values are used in compounds with polyfunctional chromophores.

The schematic below details the photolysis of compounds with polyfunctional chromophores.
For each chromophore identified, protocol rules of the compound classes with only this
chromophore type are applied. All _j_ values are accumulated in an overall _j_ value
for this photolysis reaction. Only chromophores in the top box in the schematic below
determine the products of the current reaction. All other chromophores only increase the overall _j_ value.

For details of the protocol rules of the various chromophore classes go [back to main page](https://github.com/pb866/KPP/wiki/Decision%20tree) and navigate to each class.

![Ranks of polyfunctional chromophore compounds](https://raw.githubusercontent.com/pb866/KPP/master/Manual/tabchrom.jpg?token=AWAzo-8nSIXqXRPlAGpNI_yxZNUyCahFks5alshswA%3D%3D)
![Protocol rules for compounds with polyfunctional chromophores](https://raw.githubusercontent.com/pb866/KPP/master/Manual/POLY.jpg?token=AWAzo4kLWhDoVMR09cq0i6AmjLZh_ye0ks5alsg3wA%3D%3D)

[Back to top](Polyfunctional%20chromophores)
