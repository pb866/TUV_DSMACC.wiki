# Protocol rules for organic nitrogen compounds

The schematic below details the decision tree for alkyl nitrates or compounds with
nitrate groups and additional non-chromophoric substituents. The `nit` routine
loops over all nitrate groups, accumulates the _j_ values and determines the products.
All products and _j_ values with the respective branching ratios are combined in an
overall reaction.

Further protocol rules exist for nitrocompounds, alkyl pernitrates and peroxyacyl
nitrates (PANs). Due to the lack of data, surrogate species had to be used as detailed
in the table below.

Two channels exist for nitrocompounds. A C–N bond fission occurs for the major fraction
in reaction _J(4020)_. A minor fraction re-arranges to an alkene and HONO with an
effective product quantum yield of 0.08. _J_ value 4021 is assigned to the reaction
and QY = 0.08 is scaled to the _j_ value in each reaction.

In compounds with polyfunctional chromophores including a nitro group, only the
main channel is treated for simplicity and due to the high uncertainties in the
minor channel. For polyfunctionals with only carbonyl, ketene, and nitro groups,
products are determined by the nitro group. In these cases, the main channel is
described with an overall _j_ value of _J(4020)_ and the respective _j_ values
for the other chromophores (see also the [wiki page for compounds with polyfunctional chromophores](https://bitbucket.org/pb866/kpp/wiki/Decision%20tree/Polyfunctional%20chromophores)). For all other polyfunctionals, the unscaled _J(4021)_ plus the respective _j_
values from the other chromophores is used and photolysis products are determined by another chromophore.

For more details on protocol rules for organic nitrogen compounds  with polyfunctional
chromophores, see [here](https://bitbucket.org/pb866/kpp/wiki/Decision%20tree/Polyfunctional%20chromophores)
or return to [the main page](https://bitbucket.org/pb866/kpp/wiki/Decision%20tree)
for rules of compounds with different chromophore types.


Nitrogen compound class | _j_ value
------------------------|------------------------
Alkyl nitrates          | see schematic  below
Nitrocompounds          | _J(4020)_ (main)
                        | _J(4021)_ (polyfunctionals and minor scaled by 0.08)
Alkyl pernitrates       | _J(4022)_
PANs                    | _J(4027)_ (NO2 channel)
                        | _J(4028)_ (NO3 channel)

![Alkyl Nitrate Decision Tree](https://bytebucket.org/pb866/kpp/raw/72367f1e0f5c74483fef1cbab90caa22b82fb670/Manual/NIT.jpg?token=b44c3feda2df15e650e05d87264047dd0561b407)
