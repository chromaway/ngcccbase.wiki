## Overview

Colored coins is a concept which allows one to associate additional properties with transaction outputs ("coins") in context of Bitcoin-like blockchain. This can be used to represent ownership of external objects within the blockchain (similar to Bitcoin [Smart Property](https://en.bitcoin.it/wiki/Smart_Property) concept), and, particularly, it can be used for issuance of securities (such as stocks and bonds), private currencies, etc.

When a transaction output which has additional properties associated with it is spent in a transaction, these properties might be transferred to outputs of that transaction. A special set of rules (_color kernel_, see below) is used to determine whether and how this transfer happens. 

Thus, we can assume that a party which is able to spend a transaction output which has an additional property associated with it is the current owner of that property, and when he spends that transaction output he transfers ownership of that property to a different party.

## Formal definition

(Please note that "colored coins" is not a particular technology, it is a concept which can be applied to any particular technology based on ideas mentioned in the "overview" section.)

**Color** associates certain additional properties with transaction outputs from a particular blockchain/transaction graph. This additional property is called **colorvalue**. Each output of each valid transaction has a certain permanent colorvalue.

In other words, we can define `colorvalue` as a function of two parameters: transaction output `txout` and color `Q`. Function is defined for a particular pair of `txout` and `Q` if `txout` identifies an output of a transaction which is valid in blockchain `B`, and color `Q` is defined for a blockchain `B`.

_Example_: Suppose Issuer defined color `gold` for Bitcoin blockchain. He associates a certain contract with that color, for example, he might offer redemption for physical gold. (Redemption procedure will be described below.) Thus this color `gold` has a certain meaning now: if `txout` is an unspent transaction output within the Bitcoin blockchain and `colorvalue(txout, gold) = x`, then Issuer owes `x` grams of gold to a party which controls `txout`.

Color is defined using a **color kernel** function, which is applied to each transaction independently. Output of this function depends only on a transaction which is being considered and colorvalues of inputs of this transaction. I.e.

    CK: (tx, tx_in_cvalues)->tx_out_cvalues

where `CK` is a color kernel, `tx` is a particular transaction, `tx_in_cvalues` is a vector of colorvalues of outputs references by transaction's inputs, and `tx_out_cvalues` is a vector of colorvalues of transaction's outputs.

(Note: This is similar to Bitcoin transaction validation: to check whether transaction is valid we only need to check that all of its inputs are valid, and that transaction itself is well-formed, has correct scripts and generally follows the rules. It cannot be influenced by transactions it doesn't depend on.)

Since we cannot obtain colorvalue of an input of coinbase transaction, we assume that it has special `null` color value. We can compute colorvalues for all transaction outputs in a certain transaction graph by applying color kernel to each transaction in that graph.

## Parametrized color kernels

Of course, it would be useful to introduce some scheme which would allow anyone to create as many colors as he needs. To do this, we will define parametrized color kernels: concrete color kernel for a concrete color will be obtained when one provides all necessary parameters.

Typically, a _genesis transaction output_ serves as a parameter: that is, colored coins will be "injected" into a blockchain via a particular transaction output, and from that point they can be further transferred and distributed. Usually we call this act 'issuance', and a party which performs it is an issuer. (It is similar to issuance of securities.)

### Order-based coloring

One example of a parametrized color kernel is _order-based coloring_. To find colorvalue of an output, we first need to identify a set of inputs which match it. To do this, we represent each input and output as a segment on a line.

Input `i` is represented by a segment `[a(i), b(i)]` which starts where previous input's segment ends: `a(i) = b(i-1)` and its length equals its value: `b(i) - a(i) = value(i)`. For the first input, `a(0) = 0`, i.e. it starts at origin.

In a same way, output `j` is represented by a segment `[c(j), d(j)]`, which starts where previous output's segment ends.

Now we can defined that input i matches output j if their segments overlap.

If all inputs which match output j have non-null colorvalues, then output j has colorvalue which equals its value in satoshi. Otherwise, it has `null` colorvalue.

_Order-based coloring_ is simple and straightforward, but it has certain disadvantages. First, we need transaction outputs with small amounts of satoshis in them to represent small colorvalues, but such outputs are currently discouraged by Bitcoin nodes as they can be used to create large amounts of unspent transaction outputs ("dust") which can strain nodes' resources.

Second problem is that it isn't possible to identify outputs which potentially have non-null colorvalues by considering a transaction in isolation, and for this reason thin clients which use backward scan to find colorvalues have to do this scan for uncolored outputs (ones having null colorstate), which can be very computationally expensive.
