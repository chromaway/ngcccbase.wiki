Asset definitions associate colors with meta-data such as names, units, information about issuer, etc.

For example, asset definition can be represented as a JSON object:

    {
            "color_set": [
                "obc:b3b2c25ea6366d8506ea338f8e93624af897f284a511864eafe472d283819b41:0:147478"
            ], 
            "monikers": [
                "foo"
            ], 
            "unit": 10000
    }

 * color_set is a list of color descriptors which are used by this asset
 * monikers: Names user can use to refer to this asset. First moniker in this list is a canonical name of the asset.
 * unit: Amount of colorvalue atoms in one unit of asset. Wallet's user interface shows asset values in units. Setting unit to 1 or removing this property will make unit and atom the same.



