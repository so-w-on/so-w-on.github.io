---
title: CryptoAgile SecureBoot
author: Mouna
date: 2026-10-30 11:00:00 +0800
categories: [1 Project-- PQC SecureBoot]
---
# Why try a PQC/ Hybrid signature?

# Cryptoagility?
More than a transition to PQC-robust implementations, cryptoagility is the most important implementation to adopt.

We don't know what the future holds so it's better not to make a product permanently linked to one or a couple of cryptographic algorithms for all of its lifecycle.
A foolproof algorithm today, can be vulnerable as soon as tomorrow. So each product should by design be agile when it comes to the cryptographic algorithm that it bases its security checks on.

Cryptoagility is mostly implemented by adding an abstraction layer and introducing algorithms as swappable library modules through identifiers.
It is, however, vital to ensure that this agility doesn't facilitate attacks such as roll-back. 

# CryptoAgile Implementation

# Benchmark and comparison
As per available hardware limitations (Only one Card :)), I will start by comparing resource consumption for each algorithm to find which can possibly be used in my implementation.

| Algorithm                         | Function            | Key size | Signature size | Go/No-Go with justification |
| :--------------------------- | :--------------- | -----------: | ------: | --------------------------:|
|           |       |     |    | |
|  |      |      |        | |
|  |  |   |    | |