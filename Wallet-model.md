As we allow multiple [parameterized color kernels](Colors#parametrized-color-kernels) to co-exist within one wallet, and these kernels might be incompatible with each other, it is beneficial to divide wallet into many sub-wallets which do not  interact with each other. Moreover, situation where transaction output has more than one color are possible, thus we need to disambiguate output's colorvalue.

We associate a _color set_ (that is, a set of colors) with each address wallet is aware about. Normally, all colors within a set belong to same asset, so differentiation between them is not important. (TODO: really?) When wallet tries to determine address's colorvalue, it considers only colors from that address's color set.

This means that we have a separate list of addresses for each asset. Moreover, as asset's list of colors can be updated (TODO), multiple sets of addresses might be associated with each asset, however, only one set is in 'current'.

 * TODO: deterministic wallets/HD wallets