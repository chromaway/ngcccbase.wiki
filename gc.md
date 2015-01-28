Generic coins
=============

Abstract
--------

We introduce a generic coin model, which is the generalization of the model used in Bitcoin and Bitcoin-like cryptocurrencies.
This model can be used both as a formalism for analysis and development of cryptocurrency/cryptoasset systems, and as an overlay mechanism, i.e. building a new cryptoasset system on top of an existing one.
Overlaying can be used for extension of functionality of an existing system without changes to the base consensus protocol.
This approach is also known as "colored coins" [Rosenfeld 2012, Mizrahi 2013], and generic coins can be seen as further formalization of the colored coins ideas.

In this paper we introduce the model, its interaction with decentralized consensus protocols and potential uses.

The model
---------

The key component of the model is a _transaction graph_. It is a directed acyclic graph (DAG) vertices of which are transactions and edges represent dependence of one transaction on another. (I.e. it is a graph of a transaction dependence binary relationship.)

Each transaction has zero or more inputs and zero or more output. Each input is connected to an output of a _previous transaction_, forming an edge of a graph (if the previous transaction is a vertex of the graph). Transaction `x` is said to depend on transaction `y` if `y` is referenced from one of `x`'s inputs (and thus `xy` is an edge of  the graph). 

A transaction graph is dependency-complete when it includes all transactions referenced from inputs of the transactions of the graph. If it is not dependency-complete, it is partial.

The intuition behind transactions is that transaction outputs represent "coins", and transactions spend some of exiting coins (which are referenced as inputs of a transaction) and create zero or more new coins (outputs). In this paper, we will call transaction outputs _coins_ for brevity reasons. If transaction outputs are ordered, a coin can be addressed by a transaction and an output index within that transaction.

A transaction _payload_ is data associated with a transaction which describes meaning of that transaction, e.g. values of its outputs. We assume that the payload is known for each transaction of the graph.

A transaction-induced subgraph is a subgraph induced by a set which includes a transaction and all transaction it directly or indirectly depends on. (This set can be obtained from a reflexive transitive closure of the corresponding relationship.)

A generic coin system will impose restriction on what transactions and graphs can be considered valid. When a transaction is considered in isolation, a generic coin system should be able to check whether it is well-formed. Usually transactions which are meaningless, incorrectly formatted, erroneous or have invalid cryptographic signatures are considered ill-formed. This validation is usually of a great importance for a cryptocurrency system (as it defines who can spend money, and thus, how much money is available to a person), but we will not formalize it further, we will simply assume that all ill-formed transactions are filtered out on some earlier step, and transaction graphs we consider contain only well-formed transactions.

But well-formedness is just one of validation levels (the lowest one). We are mostly interested in graph-level validation.

Every generic coin system must define a notion of validity of a transaction against a transaction graph G which includes it. It can introduced as a function `invalid(T, G)` which is yields true when true when graph G contains evidence that transaction T is invalid (e.g. a signature of T doesn't match pubkey contained in the previous transaction from G). In principle, this function can have any structure, except that we need to rule out a "spooky action at distance", i.e. transactions should not indirectly depend on transactions they do not depend on according to the graph. Thus we will demand that

     invalid(T, G) = invalid(T, TISg(T, G))

that is, a transaction is invalid w.r.t. G if and only if it is also invalid w.r.t. a transaction-induced subgraph.

Transaction T is said to be valid within a graph G if all of the following conditions hold true:

1. it is well-formed
2. it belongs to G
3. `invalid(T, G)` is false
4. all of transactions of a T-induced subgraph of G are also valid

(The intuition behind it is that we can separate a relevant part of the graph and check its validity.)

Now we can get to the main feature of the generic coin model: each coin of each valid transaction T of graph G has a deterministic `coinvalue` which can be computed using a T-induced subgraph of G. 

That is, `coinvalue(coin(T, i), TISg(T, G))` can be computed when T is valid within G.

We also need to address double-spends, as graph might have more than one valid transaction which spends same coins (thus conflicting with each other). Thus a generic coin system must also define a function `conflicts(T, G)` which yields true when T conflicts with G. It must be defined in a way which does not allow a "spooky action at distance", thus we demand that `conflicts` works locally, i.e. the following equation

    conflicts(T, G) = conflicts(T, nn(T, G))

where nn(T, G) is a neigborhood of the neighborhood of G holds true for any valid T within G. (Note: this definition is looser than possible.)

A tuple of four functions: `[well-defined(T), invalid(T, G), coinvalue(coin, G), conflicts(T, G)]` define transaction-level semantics of the generic coin system. `well-define` and `invalid` define transaction format and authorization mechanisms. `coinvalue` (together with `invalid`) established meaning. `conflicts` enforces conservation rules.

Using these concepts, we can define a notion of transaction graph correctness: a transaction graph is correct iff all of its transactions are valid and do not conflict with it. (Note: it implies dependency-completeness.)

In general, a goal of a cryptocurrency/cryptoasset system is to establish a consensus over the current state (which in the case of a generic coin model is a correct transaction graph) and provide a way to update it (add transactions to the current correct transaction graph in such a way that a resultant graph is still correct).

A generic coin model doesn't define any particular structure of a consensus mechanism, the only important thing is that it should be able to 'synchronize' the current correct transaction graph across participating nodes. Transaction-level semantics (TLS) is to a large degree separate from a consensus mechanism, thus different concrete cryptoasset systems can be obtained by combining different TLS with differnet consensus mechanisms. It's also worth noting that a concrete system might impose additional restrictions on acceptable state transitions.

One particular example of a consensus mechanism structure is a synchronization of an ordered transaction list across all nodes. A correct transaction graph can be built from an ordered transaction list in a deterministic way, thus it is enough to establish a consensus over the current correct transaction graph. Thus it is enough to create a tamper-proof log of all transactions.

Suppose function `add(T, G)` adds a transaction to a graph, i.e. the result of that function is a graph G' which includes T and all edges which correspond to T's dependencies. Having an ordered list of transacftions, we can add them to graph one by one, e.g. removing ones which do not result in a correct transaction graph. E.g. G0 is an empty graph. `G_i'` is `add(T_i, G_i-1)`, and `G_i` is `G_i'` if `G_i'` is a correct transaction graph, otherwise it is `G_i-1`. `G_N` is the current correct transaction graph built from a list `T_1..T_N`.

High-level concepts such as balances, keys, payments, etc. can be introduced on top of the base TLS. For example, in a basic case, available balance can be defined as a maximum coinvalue over all transactions which wallet can construct and add to the current graph in such a way that the result graph is valid.
