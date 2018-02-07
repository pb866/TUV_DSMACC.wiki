# Protocol rules for compounds with polyfunctional chromophores

The schematic below details the decision tree for di- and polycarbonyls, i.e.
compounds with at least 2 aldehyde and/or keto groups. This includes compounds
with additional non-chromophoric substituents such as hydroxyl or carboxyl groups.

The protocol includes rules for α-dicarbonyls and dicarbonyls linked by one or
more double-bonded carbon groups. Further rules exist for compounds bearing a C6
ring with internal keto groups or compounds with distant carbonyl groups. For the
latter compounds, rules from the mono-carbonyl decision trees are use:

- [Mono-aldehydes](https://bitbucket.org/pb866/kpp/wiki/Decision%20tree/Mono-aldehydes)
- [Mono-ketones](https://bitbucket.org/pb866/kpp/wiki/Decision%20tree/Mono-ketones)

The routine loops over all different carbonyl groups

- α-dicarbonyls
- Dicarbonyls linked by double-bonded carbon groups
- Internal carbonyl groups in C6 ring structures
- Distant single carbonyl groups

and determines the _j_ values and mechanistic data individually. For each carbonyl group,
individual photolysis reactions are generated.

Further rules exist for [compounds with a carbonyl group and a different chromephore type ](https://bitbucket.org/pb866/kpp/wiki/Decision%20tree/Polyfunctional%20chromophores) or [for other chromophore types](https://bitbucket.org/pb866/kpp/wiki/Decision%20tree).

![Polycarbonyl Decision Tree](https://bytebucket.org/pb866/kpp/raw/7738a765bc3bc2b7dc3e5874d0813da404a3a720/Manual/DICAR.jpg?token=e92883e119e8f052877806e91a0b21d7db0af863)
