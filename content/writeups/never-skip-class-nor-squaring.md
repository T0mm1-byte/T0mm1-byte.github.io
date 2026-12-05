---
title: Never Skip Class Nor Squaring
ctf: FCSC 2022
type: Fault Injection
difficulty: Easy
date: '2026-12-03'
category: hardware
author: Ker
repo: https://github.com/T0mm1-byte/ctf-writeups/tree/main/FCSC/Never%20Skip%20Class%20Nor%20Squaring
---

## Description

You have access to a server that performs RSA signatures on arbitrary messages. During the connection, this server also sends you the encrypted flag that you need to decrypt.

The server is compromised and it is possible to inject glitchs to skip the square operations in the square and multiply algorithm used to perform the modular exponentiation of RSA.

Find the decryption key and recover the flag.

## Overview

This challenge is made of a .py file that contains the server encryption logic and a docker file to host the server locally.

## Solution

This challenge is very similar to [Never Skip Class Nor Multiplication](/writeups/never-skip-class-nor-multiplication/) but the solution is a bit less trivial. After some tries with small numbers I noticed that if I take the results for each skip two consecutive results may be different or equal. If I put a 1 for a difference and a 0 for an identity and my exponent has n bits I get exactly the n-1 most significant bits of said exponent. One example with small numbers is x=2, d=13 (1101) and n=1. The results for skipping each bit are [8192, 512, 128, 128] that is 110 following what I said earlier. I don't know if there is a way to get the last bit but obviously there are only 2 possibilities so I just tried both of them. This method works simply because if I have a 00 the operations are "square square" while if I have 01 the operations are "square square multiply". It's easy to see how if I cancel the first square in round i and then the second one in round i+1 the results are the same because the algorithm is doing the same operation. That means that it doesn't matter what comes after a 0, the results of skipping a 0 and skipping the squaring of the bit after a 0 will always be the same. That's obviously not true for 1 because the operations will differ. Here's the implementation of the attack:

```python
from pwn import *
from Crypto.Util.number import long_to_bytes

io = remote("localhost", "4000")

data = io.recvuntil("msg = ").split()
n = int(data[2])
e = int(data[5])

msg = b"aaa"
bits = [None]*512
vals = list()

for i in range(-1, 512):
    io.sendline(msg)
    io.recvuntil(b"skip = ")
    io.sendline(str(i).encode())
    vals.append(int(io.recvline()))

for i in range(1, 512):
    bits[i - 1] = "0" if vals[i] == vals[i+1] else "1"

ct = int(io.recvall().split()[-1])
for b in "01": 
    bits[-1] = b       
    d = int("".join(bits), 2)
    pt = long_to_bytes(pow(ct, d, n))
    print(pt)

io.close()
```

The flag is *FCSC{4f26ff30464a6bbeaefcfdddce92a18cb0836a236d2706aac8c81d99de}*
