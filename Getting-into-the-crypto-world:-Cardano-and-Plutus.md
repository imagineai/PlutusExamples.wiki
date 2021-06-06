## Introduction

As functional programmers and Haskell lovers, we are often interested in any problem that can be solved elegantly and with confidence about correctness. Besides that we are convinced that for general purpose applications correctness, clarity, concurrency, determinism and a lot of more good characteristics are important, it was common for us to be outside of the mainstream industry applications: we are the crazy mathematical guys who love a completely different programming language from the most commonly used ones. But last years something new and revolutionary appeared in the world aiming to change considerably the way that people interacts, interchange goods, services and specially money, in a trusted decentralized environment: the blockchain. Perhaps given that nobody wants to lose money, the importance of having a really trusted programming environment now is much higher than before. Now all the benefits that we’ve proclaimed from always are more desired and the pure functional programming is receiving more attention. We listened about Cardano and definitely want to know more, so this post is about the first touch with the crypto-world of an experienced functional Haskell programmer.

## Blockchain

The concept of blockchain was introduced in the famous bitcoin paper [1], based on Adam Back’s previous research [2]. The problem to solve consists of how to ensure the truth of a transaction between two pairs. An option is to rely on a third party certificating the validity of the interchange: it’s the way that the traditional bank system works. But what if we want to avoid a central entity to trust controlling every transaction? Let’s think that Edu sends an amount of K “coins” to Ale. How Edu can trust that his money was received? If Ale were a non-decent person, he could lie saying that the money never was received, and claim for a second payment.The basic idea of blockchains consists of a network where people collaborate to validate transactions: Edu announces that he sends the K coins to Ale, then someone in the network decides to validate the transaction checking that Edu has at least K coins to transfer and if everything is okay the transaction gets registered on the chain. To understand a little more about this we could answer the next two questions:

What does to validate a transaction mean?Using the network (validated) information and some cryptographic tools anyone can verify the existence and ownership of the coins involved in the transaction.

What does to register a transaction mean?Once someone validates the transaction, it needs to be pushed on the chain and to do that, the person doing the validation needs to take some information of the last transaction on the network and add it to the current one. In this way, the blockchain consists of a chain of transactions where each one depends on the previous one.

In conclusion, Ale can trust that Edu has the K “coins” because all the transactions of the network are valid, and Edu can trust that Ale received the “coins” because it will be impossible for Ale to “change” the transaction once is registered on the network, given that the following transactions on the chain depend in some way of its particular information. The robustness of this system relies on that checking transactions is a computationally expensive task and once a transaction is registered, the following will contain information of this particular one. So, if someone tries to hack the chain by changing a single transaction, they should re-register all the following transactions to the hacked one, which is calculating again all the validations. Something that doesn’t seems possible in a chain that keeps growing.

## Cardano

There isn’t exist a unique model for blockchains. The original idea of bitcoin uses the unspent transaction output accounting model (UTXO). In this schema, a transaction has inputs and produces outputs, which are unspent until another transaction uses them as inputs. Once an output is used as input of another transaction, it becomes spent and it’s impossible to use as input again. The output of each transaction specifies a hashed address (using a public key) and a value (typically a number of coins or tokens). This address indicates which transactions can use this output as input. A valid transaction using it must be signed by the owner of the private key corresponding with the address of that unspent output. So in our previous example, a transaction indicating that Edu sends K coins to Ale should receive as input other unspent transactions where the output indicates at least K coins and the address is the Edu’s public key. 

The chain consists of a connected collection of blocks receiving inputs and producing outputs, just like pure functions. Each block makes sense when it generates output from the inputs, and the validation is ensured by an asynchronous cryptographic mechanism of public/private keys. In a context of people having coins or tokens, the state of “how many coins have anyone” is not explicitly stored in someplace but can be calculated from the unspent outputs in the chain.

Here is where pure functional programming becomes essential: a pure function is absolutely deterministic and immutable, properties that a secure blockchain needs to have. The nature of the UTXO model fits perfectly with functional programming and that’s the reason why Cardano is built on Haskell. 

## Plutus

A smart contract is an application implementing a protocol where two or more parties can interchange assets. Each blockchain offers a way to implement applications which can register trusted transactions. 

Plutus is a functional language designed for implementing smart contracts for the Cardano blockchain. It is a general purpose language developed in Haskell and provides a mechanism for writing Haskell programs which are compiled to the Plutus language. 

Any smart contract can perform two kind of actions: on-chain and off-chain. The on-chain actions consist of any interaction with the blockchain, like registration of transactions and queries about unspent outputs. The off-chain part of a smart-contract consists of any custom logic related to it and it’s executed in the user machine. The Plutus platform offers a complete Haskell library for implementing applications and it’s explained in detail in [3] and [4].


## References

[1] Bitcoin: A Peer-to-Peer Electronic Cash System. https://bitcoin.org/bitcoin.pdf<br>
[2] Hashcash - A Denial of Service Counter-Measure. http://www.hashcash.org/papers/hashcash.pdf<br> 
[3] Plutus Platform - An IOHK technical report. https://hydra.iohk.io/build/5735420/download/1/plutus.pdf<br>
[4] Plutus: what you need to know.
