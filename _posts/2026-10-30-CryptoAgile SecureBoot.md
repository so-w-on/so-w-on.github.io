---
title: 1_1 CryptoAgile SecureBoot
author: Mouna
date: 2026-10-30 11:00:00 +0800
categories: [1 Project-- PQC SecureBoot]
pin : true
---
# Cryptoagility?
Crypto-agility is at least as important as choosing a suitable post-quantum algorithm. We can't know which algorithms will remain secure over a product's lifetime, so it's best not to permanently tie a device to one cryptographic scheme.
An algorithm that is secure today can be vulnerable as soon as tomorrow. So each product should by-design be agile when it comes to the cryptographic algorithm that its security checks rely on.

In practice, crypto-agility is implemented through an abstraction layer where algorithms are swappable modules with identifiers in the signed metadata.

It does introduce some limits/risks:

* Downgrade attacks: An attacker shouldn't be able to exploit the possibility to change the algorithm, to make the device use a weaker one. Which is why the algorithm ID should be covered by the signature coupled with a policy of accepted schemes (a white-list)

## CryptoAgile Implementation
TBD

# Why try a PQC/Hybrid signature?
TBD (less cryptanalysis done for newer schemes, device lifetime vs quantum threat, mosca)

# Benchmark and comparison
With the current available hardware (Only one Card :) STM32 Nucleo-F446RE), I'll start by comparing resource usage to find which algorithm can realistically be used in my implementation.

Different sides bear the usage cost: on the signing side (PC) or on the verifier side (bootloader on the card)

I mainly want to minimise the cost on the verification side (the bootloader itself).

## Algorithms

| Algorithm | Public key size (bytes) | Signature size (bytes) | Go/No-Go with justification |
| ECDSA  | 64 raw (33 compressed) |  64  | Baseline implementation of the bootloader |
| ML-DSA (FIPS-204) | 1952 | 3309 | Will RAM & flash fit?
| SLH-DSA (FIPS-205)  | 32 to 64 | ~7.9KB to ~50KB | secondary to FIPS204 Large signatures vs. header size |
| FN-DSA-512 | 897  | ~666 (verify) | Standard not yet final |
| LMS (SP 800-208) | 56 | ~1.5 to 2.5KB (/parameter) | Strict state management: impact on signing side. Cheap verification; stateful signing |
| Hybrid (ECDSA + ML-DSA or LMS) | sum | sum | Both signatures must verify |

## Test platform
All of the project uses the STM32 NUCLEO-F446RE (Cortex-M4F, 180MHz, 512KB flash, 128KB SRAM, no hw crypto acceleration)