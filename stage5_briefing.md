# BLACKOUT PROTOCOL — Stage 5: The Vault

**Target:** `vault.nightshift.ctf:9443` (TCP)

This is a live service, not a file. You'll need to write your own
client — there's no HTTP, no REST, no JSON. It speaks the exact same
binary protocol you reverse-engineered in Stage 4.

## What you need before you start

- The **client secret** recovered from Stage 3's firmware config.
- The **PIN** recovered from Stage 4's network capture.

If either of those feels shaky, this stage will not tell you which one
is wrong — it just rejects you.

## The handshake

Each TCP connection gets exactly one attempt. The sequence is:

1. **You → Vault:** send a packet with `flags = 0x02` (NONCE_REQ).
   Payload = your client secret (raw ASCII bytes, no encoding).

2. **Vault → You:** if your secret is correct, you'll get a packet with
   `flags = 0x03` (NONCE_RESP). Payload = a fresh 8-byte random nonce.
   This nonce is good for **this connection only** — close it, and it's
   gone. There's a short window to use it before it expires, too.

3. **You → Vault:** send a packet with `flags = 0x04` (AUTH_REQ).
   Payload = the **first 16 bytes** of:
   ```
   HMAC-SHA256(key = PIN, message = nonce + client_secret)
   ```
   (PIN and client_secret here are both raw ASCII bytes, concatenated
   in that order for the message.)

4. **Vault → You:** if the proof checks out, you'll get `flags = 0x05`
   (AUTH_OK) with a short string payload — that's your reward for this
   stage. Anything else (`flags = 0xFE`, ERROR) means something was
   wrong — the reason is in the payload as plain ASCII, but it won't
   tell you *which* of your two secrets was wrong if both steps were
   attempted together.

## Why you can't just replay a captured handshake

Every connection gets its own nonce. The server only ever checks the
nonce it generated for *that specific connection* — not any nonce
value you send it, and not one from a capture you made earlier. You
have to perform this handshake live, in real time, with a script.
Point-and-click tools (Wireshark, netcat by hand) won't be fast or
precise enough — write something that speaks the protocol.

## What this unlocks

The key fragment returned by AUTH_OK is one of the inputs to the final
stage.
