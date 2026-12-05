---
title: Never Skip Class Nor Multiplication
ctf: FCSC 2022
type: Fault Injection
difficulty: Easy
date: '2026-12-03'
category: hardware
author: Ker
repo: https://github.com/T0mm1-byte/ctf-writeups/tree/main/FCSC/Never%20Skip%20Class%20Nor%20Multiplication
---

## Description

You have access to a server that performs RSA signatures on arbitrary messages. During the connection, this server also sends you the encrypted flag that you need to decrypt.

The server is compromised and it is possible to inject glitchs to skip the multiply operations in the square and multiply algorithm used to perform the modular exponentiation of RSA.

Find the decryption key and recover the flag.

## Overview

This challenge is made of a .py file that, as the description suggests, implements RSA.

## Solution

At each run the algorithm chooses two random 512 bits prime numbers (p and q) to generate n and d while e is constant. Then it reads the flag, encrypts it using e and n and then gives us the ciphertext. It doesn't give us p and q (obviously) but it says n at the start. Before the program prints the encrypted flag there is a for loop of 1025 cycles where in each of them the user can insert a message and the index of a single exponent bit to skip. The program will then exponentiate the message given using d and n skipping the bit requested and print the result. The attack is pretty easy. I sent the same message all 1025 times and used as skip each integer between -1 and 1023. With -1 I got the result without skipping bits that I used as reference. Each result I got from other indexes was compared to the reference: if they are the same I skipped a 0 (since nothing changed), if they differ I skipped a 1. This way I made a full recovery of d and I used it to decrypt the flag.

```python
from pwn import *
from Crypto.Util.number import long_to_bytes

io = remote("localhost", "4000")

data = io.recvuntil("msg = ").split()
n = int(data[2])
e = int(data[5])

msg = b"aaa"
bits = list()
io.sendline(msg)
io.recvuntil(b"skip = ")
io.sendline(b"-1")
ref = int(io.recvline())

for i in range(1024):
    io.sendline(msg)
    io.recvuntil(b"skip = ")
    io.sendline(str(i).encode())
    val = int(io.recvline())
    if ref != val:
        bits.append("1")
    else:
        bits.append("0")

d = int("".join(bits), 2)
ct = int(io.recvall().split()[-1])
pt = long_to_bytes(pow(ct, d, n))
print(pt)

io.close()
```

The flag is *FCSC{c78e6725a5056d13b63cc4e8a98f6f6f7c6c091ecf0523377035d8faf203b20d}*
