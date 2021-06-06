## Introduction

We want to go a little deeper into the Cardano environment implementing some example using the Plutus platform. It offers a nice application where we can write Haskell code, compile it and visualize a simulation of transactions in the blockchain [1]. The basic tutorial is good to understand preliminaries and the ingredients of a smart contract [2]. 


## Terminology

Script: 

Datum: Carried by a transaction which is paying to a script

Redeemer: Carried by a transaction which is spending funds from a script

## The example: an escrow contract

Based on the tutorial, we implemented an escrow contract where someone can sell a non fungible token (NFT) setting a price consisting on another NFT or an amount of ADA. When a sale is opened, a buyer can offer an NFT or an amount of ADA and get the token on sale. The contract validates that the information is valid and registers the transactions in the Cardano blockchain.

## The schema

A plutus application needs to define endpoints which are the inputs that can receive. 

## References

[1] https://playground.plutus.iohkdev.io/[2]  