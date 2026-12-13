---
title: 1_0 Bootloader verification
author: Mouna
date: 2026-10-01 11:00:00 +0800
categories: [1 Project-- PQC SecureBoot]
pin : true
---
# Introduction

A reliable bootloader verification is one of the basics of establishing trust in an embedded product's integrity and authenticity. In this post we explore the structure of a bootloader that verifies a sort of Magic value, the application size and version, as well as the calculated hash (to ensure integrity), and lastly a signature to check the authenticity of the verifications.
The algorithms used will be swapped for more Post-quantum robust algorithms in a later post. The goal would be to benchmark and compare the overhead in matters of resource consumption.

The setup uses an STM32 NUCLEO-F446RE board.

The initial setup can be done following ControllersTech tutorial here (Part1-3):

> Source: <https://controllerstech.com/category/stm32/stm32-custom-bootloader-ota/>
{: .prompt-info }

The tutorial uses crc32 for verification, which we swap for sha256 from tinycrypt, then for PQC algorithm in the next step.

# Tutorial Summary

After going through the tutorial, we are left with a structure as can be seen below:
A bootloader that performs a series of checks for sanity, correctness and integrity through a crc32 check, then jumps to the application.
We will be building on this squeletton so if it's not so clear, the ControllersTech tutorials 1 to 3 covers it pretty well.

In the next steps, we will switch out the crc32 for a sha256 function. Then add a signature to ensure authenticity of the header.
(In the next blog, we will go beyond classical algorithms and explore the possibility of using PQC-robust ones.)

![Desktop View](/assets/img/bootloader/BootLogicCRC.png){: width="972" height="589"}

# Hashing

The logic as was defined in the tutorial makes it quite easy to swap out the crc32 for sha256.

1. First, we will modify the application header so that it contains a SHA256 hash and a signature (for the next step).

    ```bash
        typedef struct
        {
            uint32_t magic;
            uint32_t version; /* Image version for anti-rollback */
            uint32_t size; /* Application size in bytes */
            uint8_t hash[32]; /* SHA-256 of the application */
            uint8_t signature[64]; /* signs the previous bytes of the header */
        } app_header_t;
    ```

2. We will change the header_fill to calculate the sha256 digest instead of crc32 for the application integrity, which will then be added to the header of the application.

    The header_fill file stays pretty much the same aside from the swap to sha256 in the hashing logic (Check the file in the github repo for more implementation specification)

    ![Desktop View](/assets/img/bootloader/hash256.png){: width="972" height="589"}

3. We will swap out the crc32.C file for Tinycrypt source files for sha256. These files will be included in the bootloader project to calculate the sha256 as part of the bootloader verification of the application.

    First, get the TinyCrypt files from their official repository:

    > Source: <https://github.com/intel/tinycrypt/tree/master>
    {: .prompt-info }

    We will need the sha256.c sha256.h utils.c utils.h constants.h files divided into two folders inside the Bootloader/Core/Inc/tinycrypt and Bootloader/Core/Src/tinycrypt

# Tutorial results

At the end of part3 of the tutorial, we will be able to have a successful jump from bootloader to application after verification of the magic number, the version, size, and hash.

![Desktop View](/assets/img/bootloader/Successful%20bootloader%20first%20step.png){: width="972" height="589"}

It's interesting to read the header of the binary file through a hex editor (HexEd.it is used in the screenshot below)

![Desktop View](/assets/img/bootloader/header_structure_hexedit.png){: width="972" height="589"}

We can see all the verification fields along with their values filled-in by the header_fill script.

The next step is to use HexEd.it to modify each of these fields and save the modified file, then flash each one of them and read the output through PuTTY. The goal is to purposefully trigger the errors defined in teh bootloader jump checks.

The application binaries generated are as follows:
![Desktop View](/assets/img/bootloader/Error_bin_files.png){: width="972" height="589"}

## Jump errors triggered:

The magic error is triggered by changing the first 4 bits in HexEd.it, we get the error in PuTTy output:
![Desktop View](/assets/img/bootloader/magic_error_bin_test.png){: width="972" height="589"}

The size error is triggered by zero-ing the size of the binary in HexEd.it, we get the error in PuTTy output:
![Desktop View](/assets/img/bootloader/size_error_bin_test.png){: width="972" height="589"}

The hash error is triggered by changing a character in the hash field of the header in HexEd.it, we get the error in PuTTy output:
![Desktop View](/assets/img/bootloader/hash_error_bin_test.png){: width="972" height="589"}

Then we reflash the normal application binary to test that it's still working well before going ahead to signatures and PQC:
![Desktop View](/assets/img/bootloader/return_to_normal_bin.png){: width="972" height="589"}

# Signature

The hash alone lets us avoid unintentional changes to the application that didn't result in a header update (to update the hash; the fingerprint). So we have integrity without authenticity.
Therefore, we need a signature to ensure authenticity as well.

## Process

1. Generate a pair of ECDSA keys:
    * a private one that stays in the backend (my computer)
    * a public key that will be stored and used by the bootloader.

2. Add the signature in the header_fill.py logic.
3. Add signature verification logic to the bootloader jump checks.

> At this stage, no write protection is available on the bootloader which defies the whole purpose, as we are storing the public key used for signature verification in the bootloader that can literally be overwritten by an attacker at this stage. 
{: .prompt-warning }

We will look into this later.

## Implementation

We generated an ECDSA pair of keys and added the private one to .gitignore
![Desktop View](/assets/img/bootloader/keypair%20gen.png){: width="972" height="589"}

The signature process was defined in header_fill.py using the private key.

In the github repo, you can see the whole process that also involves converting the key from a .der type to raw then a function that runs the following openssl commands to sign and double check the result:
```bash
    # Generate the signature
    openssl dgst -sha256 -sign private_key -out sig_output header_to_sign

    # Get public key from the private one
    openssl pkey --in key -pubout -out pub_key

    # Verify the signature
    openssl dgst -sha256 -verify pub_key -signature sig_output header_to_sign
```

The bootloader will have to check the signature before jumping to the application. We have to change the jump logic to the following:
![Desktop View](/assets/img/bootloader/bootloader%20jump%20signature.png){: width="972" height="589"}

* We used the ECC library files from Tinycrypt (should import the files we need into the project).
* We also copied the public key and placed it into its own file in the bootloader project (again, no write protection here makes our whole process highly fallible)

In the following image, we can see that the bootloader successfully jumps to the application.
![Desktop View](/assets/img/bootloader/successfu%20signature.png){: width="972" height="589"}

However, I noticed that the "successful jump to application" message comes a bit late compared to previous readings (before adding the signature process).

This was expected as we added another step to the check process before jumping to the application, I was just surprised that the delay is noticeable to the human eye before even attempting any measurement (this will be covered in the second part of this project on cryptoagility)