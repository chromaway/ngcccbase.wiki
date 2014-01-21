We cannot assume that colored coin wallet will be able to recognize any colored coins sent to it. Thus to make sure that transfers are safe, we need to make sure that it is only possible to send colored coins to a wallet which is ready to accept them.

This can be accomplished using _color addresses_, a new address format used by colored coins.

Simple format for color address: `<base58-encoded 80-bit color set hash>@<bitcoin address>`