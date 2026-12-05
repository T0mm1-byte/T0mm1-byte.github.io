---
title: Un Truc Qui Cloche
ctf: FCSC 2023
type: Fault Injection
difficulty: Easy
date: '2026-12-03'
category: hardware
author: Ker
repo: https://github.com/T0mm1-byte/ctf-writeups/tree/main/FCSC/Un%20Truc%20Qui%20Cloche
---

## Description

We recovered a message that was encrypted by an old server using RSA-CRT. Unfortunately, the server being a very bad shape, it can only perform a single signature at a time (or a decryption operation, which is the same operation) but this operation goes wrong. We believe that an error is introduced during the computation of one the two modular exponentiations.

You need to recover the private key to decrypt the message.

The server performs the encryption in the following way (in Python):

```python
m = int.from_bytes(b "Test message", "big")
c = pow(m, e, n)
```

The server performs the decryption (or signature) as follows:

```python
n = p * q
dp = d % (p - 1)
dq = d % (q - 1)
cp = pow(m, dp, p)
cq = pow(m, dq, q)
_, a, b = egcd(p, q) # Extended GCD
m = (a * p * cq + b * q * cp) % n
```

To convert the message into a sequence of bytes, use:

```python
m = m.to_bytes((m.bit_length() + 7) // 8, "big")
```

## Overview

Nothing to say, there is a docker file that has to be run. 

## Solution

The description tells that the algorithm is a faulty RSA-CRT. In the book "Serious Cryptography" I've found a mention of an attack specifically for RSA-CRT that allows to get d simply having a correct and an incorrect signature, called Bellcore attack. 

<img src="/images/writeups/2fe189f0-a984-436f-8add-3de6a42d9400.png" alt="Figure from the Un Truc Qui Cloche writeup" width="1080" height="927" loading="lazy">

That's not the case unfortunately but it also mentions that there is a variant that allows to retrieve d knowing just one faulty signature and the plaintext submitted: exactly what I was looking for. I found more details about the attack in the paper "On the importance of eliminating errors in cryptographic protocols".

<img src="/images/writeups/e3e46072-4931-490c-9bbd-9006b8462469.png" alt="Figure from the Un Truc Qui Cloche writeup" width="925" height="348" loading="lazy">

Then I wrote a script to perform the attack (I chose m = ct-1 because I'm lazy).

```python
from pwn import *
from math import gcd

io = remote("localhost", 4000)
ct = int(io.recvuntil(b">>>").split()[6])

m = ct-1
io.sendline(str(m).encode())
data = io.recvall().split()
e = int(data[11])
n = int(data[14])
s = int(data[17])

io.close()

S = pow(s, e, n)
q = gcd(m-S, n)
p = n//q
phi = (q-1)*(p-1)
d = pow(e, -1, phi)

pt = pow(ct, d, n)
pt_len = (pt.bit_length() + 7) // 8
flag = pt.to_bytes(pt_len, "big").decode()
print(flag)
```

The flag is *FCSC{1ec0d4b4c2de4329e2431fb65d229fb7ba2fbf93206e8c273ca22172bdb64d99}*
