# BLACKOUT PROTOCOL — Stage 2: The Cipher Onion

This stage has **no standalone handout** — everything it needs comes from
correctly decoding the Stage 1 recon dossier. If you haven't completed
Stage 1 yet, start there.

## What you should already have, from Stage 1

- The encoded blob (recovered by Caesar-decoding the archive fragment)
- The Playfair keyword (recovered from the Morse-coded beacon log)
- The Hill cipher matrix (recovered from the Base58 access token)
- The Vigenère key (recovered from the NATO-phonetic voicemail transcript)

If any of those four don't feel solid, re-check Stage 1 — this stage will
not be solvable with a wrong or missing value, and it will not tell you
which one is wrong.

## The chain you need to reverse

Starting from the blob you recovered in Stage 1:

1. **Base85** decode
2. **Single-byte repeating XOR** — not given anywhere, must be recovered.
   Brute-force all 256 byte values against the decoded bytes. More than
   one will produce plausible-looking all-caps letter output — that's
   expected, not a bug or a dead end.
3. **Vigenère** decrypt, using the key from Stage 1.
4. **Playfair** decrypt, using the keyword from Stage 1.
5. **Hill cipher** (2×2) decrypt, using the matrix from Stage 1.

## How to actually solve it

Don't stop at step 2. Run *every* plausible XOR-byte candidate through
the rest of the chain (Vigenère → Playfair → Hill). Only one candidate
will bottom out in a real English word — that's your answer.

## What this unlocks

The final recovered word is the **repeating-byte XOR key used to protect
the edge device's firmware configuration blob** — required for Stage 3
(firmware reverse engineering).
