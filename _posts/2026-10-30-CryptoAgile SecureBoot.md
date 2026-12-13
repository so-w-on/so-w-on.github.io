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
To make the implementation cryptoagile, the following changes were introduced, spanning the header structure (bootloader and application), bootloader check logic, application header filling script:

### header structure:
The new header structure has two new fields : algorithm id and signature length.

The goal is to be able to switch signing algorithms using a sort of whitelist for supported algorithms. This bootloader checks the algorithm id field to determine which algorithm was used to sign the application. If that specified algorithm is part of the whitelist, it can proceed to verifiying the signature and the hash, otherwise it doesn't jump to the application.

As we are switching algorithms, their characteristics also change. One very importnat characteristic is the signature length, which is why we introduced it as a header element.

```bash
typedef struct
{
    uint32_t magic;
    uint32_t version; /* Image version for anti-rollback */
    uint32_t size; /* Application size in bytes */
    uint32_t alg_id; /* Crypto-agility: Id of the algorithm used and expected*/
    uint32_t sign_len; /* Crypto-agility: signature length varies with algorithm changes*/
    uint8_t hash[32]; /* SHA-256 of the application */
    uint8_t signature[]; /* signs the previous bytes of the header, length will use sign_len parameter */
} app_header_t;
```

On the application binary file, we get the following header structure:

![Desktop View](/assets/img/bootloader/header_structure.png){: width="972" height="589"}

### Bootloader check logic:

The cryptoagile logic is quite simple: instead of directly calling the verification function in the "bl_jump.c" file of the bootloader, we use a generic verify() function that will compare the algorithm specified in the provided header with the bootloader's whitelist to use that algorithm's verification function, if it's in the whitelist.

This logic is defined in the "sign_abstraction_alg.c" and "sign_abstraction_alg.h" files which are a spinoff of HAL files.

We also add folders that will contain a file per supported algorithm where we put the specific logic of each algorithm and a public key file per algorithm.

### Application header filling script:

Most of the logic used in the previous implementation stays the same. The major changes are through the header structure and introducing an algorithm argument.

# Why try a PQC/Hybrid signature?
The threats to current cryptography schemes are evolving everyday: whether it's through AI or Quantum computers, NSA, CISA, NIST, ANSSI are all urging organizations to transition to post-quantum cryptography. 

Hybrid schemes are mostly used during the transition because PQC schemes are still relatively new, so there's less cryptanalysis evidence of their robustess.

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
All of the project uses the STM32 NUCLEO-F446RE (Cortex-M4, 180MHz, 512KB flash, 128KB SRAM, no hw crypto acceleration)

## Adding an additional algorithm, LMS example:



## Initial results:
To be able to measure resources, we added a benchmark and measurement file that:
* Counts CPU clock cycles using CoreDebug and DWT
* Calculates the stack high-water mark

You can find more details on these functions in the github page, but the most important thing to note is that we initialize the benchmark that counts cpu cycles as soon as the clock is configured (through SystemClock_Config()), we also initialise the stack paint calculator at the beginning of main(), and take the displayed measurements right after the bootloader verification bootloader_is_app_valid() returns.

### ECDSA P-256 tests:

*These tests were done before adding any support for additional algorithms*
Following is the output we got through serial in PuTTy when rebooting the card after we have flashed, in order, the right application binary, application binary with modified magic number, application binary with a mosified reset counter, application binary with a null size, application binary with a hash manipulation through application bytes, application binary with a signature modification in the header, application binary with algorithm id modification in the header, then finally the right application binary file.

![Desktop View](/assets/img/bootloader/ErrorFiles%20testing.png){: width="972" height="589"}

Of course, some of these negative tests don't even make it to the bulk of the operation (hash and signature verifications), which explains the low resource usage values.

### LMS tests:
