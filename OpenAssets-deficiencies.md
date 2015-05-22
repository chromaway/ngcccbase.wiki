# OpenAssets deficiencies

## Introduction

OpenAssets deficiencies are already a common knowledge among the people who work with colored coin protocols, but so far there was no document which explains them in details.


## Historic context

Problems largely stem from the fact that the protocol was finalized before it was carefully analyzed and reviewed by experts:

 * Flavien Charlon [requested feedback](https://www.mail-archive.com/bitcoin-development%40lists.sourceforge.net/msg04634.html) for an OBC-based version of OpenAssets (which was radically different from the modern version) on April 6, 2014.
 * This version was harshly criticized by Bitcoin mailing list participants.
 * [A week later](https://www.mail-archive.com/bitcoin-development%40lists.sourceforge.net/msg04822.html), on April 11, Flavien have proposed a version which encodes color values in OP_RETURN output, which is the same protocol which is in use now.
 * A live version of CoinPrism was launched on [May 14](http://www.reddit.com/r/Bitcoin/comments/25j3fz/coinprismcom_coloredcoins_are_now_live/), but no source code was provied. 
 * Particularly, there was no thin client code (CoinPrism backend was a full node), so thin client code efficiency could not be assessed.

Obviously, backwards-incompatible changes to the protocol could not be recommended after the live launch.

## Deficiencies

### Thin client efficiency: assets are not isolated from each other

**Description.** OpenAssets protocol [requires](https://github.com/OpenAssets/open-assets-protocol/blob/master/specification.mediawiki#asset-transfer-outputs) client to validate all inputs and outputs of a transaction:

> These two sequences are built by taking each input or output in order, each of them adding a number of asset units equal to their asset quantity. The process starts with the first input of the transaction and the first output after the marker output.

> After the sequences have been built, the asset ID of every asset unit in the input sequence is assigned to the asset unit at the same position in the output sequence until all the asset units in the output sequence have received an asset ID. If there are less asset units in the input sequence than in the output sequence, the marker output is considered invalid.

This means that client must know asset IDs and values of all inputs before it can validate a transaction.

This can create a significant problem for thin clients, which would need to validate not just the asset they're receiving, but also all the assets it have ever interacted with via atomic swap transactions.

For example, suppose a wallet is optimized to work with a specific asset of a specific issuer, e.g. gold. But a gold coin it receives might have been bought for USD at some point of its history, and now this client needs to check both gold and USD asset history to validate this coin. Thus, in general case, amount of data which is sent for validation is unbound, even for a wallet which is designed to work with a limited number of assets.

**Importance.** This deficiency creates a real, intractable problem for applications involving validation on resource-constrained devices, e.g. **smart property** and authentication/authorization-like applications, such as tickets, passes etc. Indeed, suppose a smart property device like a car grants access to a colored coin owner. When ownership is transferred, it needs to validate a coin. In a situation where a car was bought using an atomic swap transaction for gold, car's smart property chip will need to validate both car coin and gold coin, but gold transfer history might involve millions of transactions, and thus it might be not possible to validate it within a constrained memory available to the chip.

Likewise, when ticket was bought for colored-coin-USD, a ticket verification device would need to go through colored-coin-USD history, etc.

Thus we can conclude that OpenAssets is not suitable for smart property and property market applications, which are considered one of the biggest practical colored coin applications.

But this also make it less useful for currency-like applications: if a currency based on OpenAssets protocol can't be used to buy smart property (unlike currency based on other colored coins protocols), it is less useful to end users.

But even if we put smart property and similar applications aside, this deficiency can lead to a bad performance for all thin clients, as a wallet needs to validate even assets it haven't received. Thus quite likely mobile wallets built on top of OpenAssets protocol will have to resort to a centralized validation, which largely undermines the whole idea of using colored coins. (Why not just use SQL if you can't validate it anyway?)

**Analysis & possible solutions.** The root cause is that OpenAssets input/output matching depends on colorvalues of inputs, and thus cannot be decided locally having only the transaction in question and its nearby transactions.

 This could have been addressed on the protocol design stage: the problem could be avoided if marker output included not only output values, but also asserted input values, or just input/output grouping. In that case it could be possible to validate individual groups rather than a whole transaction at once.

A protocol amendment can be made to make validation more permissive. This might lead to disagreement between old and new clients: old ones might not be able to see coins sent by new clients, which makes this protocol amendment problematic.

**Comparison to other protocols.** [The theory of colored coins](https://github.com/bitcoinx/colored-coin-tools/wiki/colored_coins_intro) article recommends to design color kernels in such a way that each color can be validated in separation, thus we can attribute this deficiency to a disrespect to established practices.

Many of colored coins protocols, such as OBC, EPOBC and CoinSpark are free from this deficiency and allow validation to be performed for an individual color, or even on the output granularity.

Moreover, OBC family of the protocols can be further improved with follow-the-satoshi approach, further reducing maximum proof size down to a level which is similar to what is required for SPV validation.

### Lack of non-reissuable assets

OpenAssets assets are identified by a hash of isser's scriptPubKey. This allows the issuer to create as many issuance transactions as he wished to, at any time, which means that the total number of colored coins of a specific asset is not bounded.

Flavien Charlon claims that non-reissuable assets can be created by destroying a private key used during issuance, but since it is impossible to prove that the key was destroyed, de-facto it's not possible to guarantee that an asset is non-reissuable.

#### Historic context

Genesis-based and address-based issuance methods have been extensively discussed since the first colored coin standardization effort in Autumn of 2012. We found that address-based issuance makes follow-on issuance easy to implement, but it makes control over how many colored coins are issued hard (or impossible to implement), which creates problems both for an issuer and for holders.

A clear solution to this problem was [proposed by Albert Hendriks](https://github.com/bitcoinx/colored-coin-tools/wiki/Define-coloring) in the April of 2013: he proposed to separate a notion of "color" and "asset". A color is a single, distinguishable batch of colored coins created in a single genesis transaction, and thus finite by definition. An asset is a set of colors.

This allowed an unificiation of genesis-based and address-based approaches: colors are issued in genesis transactions, but asset can be assoicated with a particular address (or scriptPubKey), and thus client software can automatically identify all colors associated with a particular asset.

Early versions of OpenAssets protocol had a notion of non-reissuable colors (particularly, those which were co-authored by Vitalik Buterin), but this was removed in the final version of the protocol.

#### Problem 1: lack unique assets (smart property)

Many applications require assets to be unique, e.g. when a colored coin is associated with a particular physical object. One example is a smart property: a device which can only controlled by its owner, who is identified by cryptographic means. Another example is property registry: a person who owns a real estate title can authenticate himself by cryptographical means.

The whole point of using Bitcoin protocol for this kind of applications is that it enforces uniqueness during transfers (by preventing double-spending), thus making ownership tokens transferrable (and thus sellable).

This means that OpenAssets, which lacks a notion of unique assets, is unsuitable for this kind of applications. The fact that the issuer might destroy his private key is not a solution, as it's not possible to enforce or guarantee that. And if the issuer is able to issue more colored coins, he retains a control of the property, and thus make colored coin ownership tracking method no better than a centralized ownership tracking.

Let's consider a concrete example: In cases with genesis-based colored coins, a car manufacturer can embed a genesis hash (which identifies the color) into car's ownerhship check chip. Ownership token can later be transferred to the buyer, and nobody, nor even car manufacturer will be able to override this without removing the chip.

On the other hand, address-based colored coin protocols, such as OpenAssets, leave a back door: the original issuer might retain a private key which can be used to create additional tokens, indistinghishable from the original one on the protocol level. The issuer might claim that the private key was destroyed, but this cannot be enforced. Even if the issuer willingly tries to destoy the private key, there is a number of ways how it might be leaked at later time:

 * the device which was used to create colored coins might be compromised
 * private key might remain on the device due to a hardware or software defect
 * keys can be leaked due to problems in PRNG
 * keys can be stolen by a rogue employee

Thus we conclude that OpenAssets is fundamentally less secure for this kinds of applications.

#### Problem 2: lack of finite assets

Some assets are valuable only as long as they exist in finite amounts. Some examples:

1. limited issue music album licenses
2. closed club membership cards
3. a currency which is deliberately in a finite supply
4. non-dilutable shares

Note that in these examples issuer of the coins has no special role after the coins were distributed, as these coins aren't supposed to be redeemed. Thus an argument that "you have to trust the issuer anyway" is not applicable here. 

Indeed, a closed club members might want to use colored coins specifically if they do not want for originator to have any special powers. After colored coins are created and distributed, club members can check each others card without issuer's involvement.

In the fourth example, nominally the company itself it the issuer, but in practice, there is always a physical person who has a higher degree of control over the process. For example, a CTO migth prepare software and hardware used for issuance, and he might save a private key (e.g. using a modified version of software) in order to have a backdoor. If a shareholder agreement specifies that a finited number of non-dilutable shares will be issued, and at later point a CTO, in disagreement with with other shareholders, issue additional shares, a colored coin based shareholder registry will be considered invalid.

#### Problem 3: private key leak makes owner registry useless

OpenAssets doesn't distinguish between different issuance batches on the protocol level. This means that additional batches created by an attacker who have stolen the issuing  private key(s) will be indistinguishable from the legitimate coins.

Let's consider a concrete example: A company wants to create a new payment system, it issues OpenAssets colored coins and writes a legal contract that defines that these colored coins can be exchanged for US dollars. Colored coins go into circulation, and at some point later private key is stolen. Attacker creates colored coins worth billions of US dollars and tries to exchange them to bitcoins through anonymous exchanges. Fake US dollars flood the market, which soon gets noticed, exchanges are halted, merchants are notified that they should no longer accept this kind of US dollars and users are notified as well.

This is already a bad scenario (as we will demonstrate in the next section, it is preventable), but more importantly, OpenAssets makes damage control and liquidation hard or impossible.

Normally we'd like to separate legitimate coins which were issued by the company itself and represent claims on its assets from fake coins created by the attacker. But OpenAssets protocol deliberately does not distinguish different issues of colored coins. Which means that:

1. Neither merchants nor users can check whether coins they have in the wallet are fake or not. They will need a special "forensic" client to be able to do so.
2. The contract which is signed by the issuer cannot be restricted to legitimate coins only, which means that company's liabilities can exceed its assets by many order of mangitude, which means that legitimate owners might be diluted (unless the court can recorginize the fake coins and specify that they do not represent valid claims).
3. Investigators and the court will have to use a special "forensic" OpenAssets client (or do manual investigation using block explorer), as regular clients cannot distinguish different batches.
4. Real and fake coins can be mixed. The court will have to define how this can be handled. 

This means that in order to deal with a clean up after a private key leak, unless we want the legitimate currency owners to be diluteled (i.e. get tiny fraction of what they should own), the court/investigators/issuer will have to define a protocol which 1) differentiates between different batches and 2) can deal with the situation where coins from different batches are mixed. They will also have to implement this protocol in software.

This means that by itself OpenAssets is very poorly prepared to deal with this situation, which is, unfortunatley, quite realistic, as cybersecurity risks cannot be fully eliminated.

It's worth noting that if we had to rely on issuer's trustworthiness and his ability to keep ownership database secure, we won't need colored coins in the first place.

A fraudulent issuer might leak private keys on purpose, as it would allow him to steal the assets. In general it is a bad idea to let the person who owes you money to control the records which specifies how much he owes. While OpenAssets protocol doesn't allow the issuer to manipulate individual entries, it allows the issuer to poison the whole registry by leaking his private keys.


#### Problem 4: No fine grained control over issuance

OpenAssets protocol supports multi-sig scriptPubKeys, thus allowing configurations more secure than a single private key: e.g. its possible to implement a policy where signatures of three board members will be required to approve a new issue of shares.

But there is a problem that users have no power but to accept new issuance, as long as it is properly signed.

We already described a problem in the previous section: private keys might be stolen. In case with OpenAssets, it leads to immediate, irrepearable damage.

But as was established during colored coin research in 2012-2013, cybersecurity risks can be mitigated through issuance policies. E.g it can be defined that new batches become effective only 5 days after they were published on the blockchain.

Let's consider the same scenario as was discussed in the previous section: Attacker, who have stolen issuing private keys, creates colored coins worth billions of US dollars. But he can't to exchange them to bitcoins immediately. After this illegitimate transaction is published on the blockchain, issuer have 5 days to mitigate the damage warning users, traders and merchants.

Thus in this case the attack might lead to a disruption of service, but it won't lead to irreparable financial damage done to the company itself, traders, users and merchants.

#### Possible solutions

Unique and fixed assets can be added to OpenAssets by introducing a new kind of asset identifier based on genesis transaction hash.