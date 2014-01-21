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