# BLACKOUT PROTOCOL — Stage 6: Recovery (Finale)

**File provided:** `stage6_puzzle.txt`, `flag_final.enc`

This is the last stage. Two independent things need to be true before
you can decrypt the flag — one you already have, one you don't yet.

## What you already have

The key fragment the Vault gave you at the end of Stage 5.

## What's new: a weak RSA key

`stage6_puzzle.txt` contains three numbers:
```
n = ...
e = ...
c = ...
```
This is a textbook RSA setup — `n` is a public modulus, `e` is the
public exponent, `c` is a ciphertext. Normally, factoring a modulus
this size would be completely infeasible.

**This one isn't normal.** The two prime factors of `n` were chosen
close together on purpose. Look up — or derive — a factorization
method that is specifically fast when a number's two factors are near
each other, rather than one that works by brute-force or general
trial division. It will factor this modulus in well under a second, no
matter how big `n` looks.

Once you have the two factors, the rest is standard RSA: recover the
private exponent, decrypt `c`, and you'll have a short string.

## Combining both pieces

```
AES key = SHA256( vault_fragment + rsa_secret )            (32 bytes)
AES IV  = SHA256( rsa_secret + vault_fragment )[:16 bytes]
```
Note the concatenation order is **different** between the key and the
IV — pay attention to which piece goes first in each.

`flag_final.enc` is AES-256 in **CTR** mode, encrypted with that key
and IV. Decrypt it to get your flag, in `CTF{...}` format.
