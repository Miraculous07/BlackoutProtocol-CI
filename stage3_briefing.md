# BLACKOUT PROTOCOL — Stage 3: Firmware Recovery

**File provided:** `firmware.bin`

Pulled from an edge sensor's last OTA update cache before it went dark.
This is a raw memory dump, not a runnable program — there are no ELF
headers, and it won't execute as-is. Treat it the way you'd treat a
firmware extraction: static analysis only.

## What you're looking for

Somewhere in this binary is a small **XOR-encrypted configuration
blob** containing device identity and access information. You will need
the answer recovered at the end of **Stage 2** to decrypt it.

## Where to start

- Stripped of symbols — don't expect function names to help you.
- Run `strings` on it. You'll see a couple of short, human-readable
  banner lines, and at least one chunk of text that starts with a
  short all-caps tag followed by garbage. That tag is your anchor —
  search for it directly (a simple byte/string search is enough, no
  disassembler required for this part).

## A warning

You will find **more than one** blob that looks like it fits the
pattern. Only one of them is real. Decrypting the wrong one with the
right key will not throw an error — it will just produce garbage that
looks vaguely plausible if you don't check it carefully. Verify that
what you recover actually parses as valid structured data before you
trust it and move on.

## What this unlocks

The recovered config contains a value needed for **Stage 5** (Vault
authentication), and a hash that must be matched against a value you
have not found yet — keep it, you'll need it again in **Stage 4**.
