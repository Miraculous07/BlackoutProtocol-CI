# BLACKOUT PROTOCOL — Stage 4: Signal in the Noise

**File provided:** `capture.pcap`

A capture of the edge device's uplink traffic to its gateway, pulled
from the same recovery window as the firmware dump. Open it in
Wireshark, tshark, or Scapy — it's a standard pcap file.

## What you're looking at

The device speaks a small custom binary protocol over UDP — not HTTP,
not anything you'll get a dissector for automatically. Each application
payload follows this layout:

```
offset  size  field
0       2     sync word        (0xAA55, big-endian)
2       1     sequence number
3       1     flags
4       1     payload length (N)
5       N     payload
5+N     1     crc8 (poly 0x07, computed over everything before it)
```

Flags you'll encounter:
- `0x00` — ordinary telemetry (sensor noise, not relevant)
- `0x01` — a fragment of a larger reassembled message
- `0x02` / `0x03` — a nonce request/response handshake (format
  reference only — the actual values in this capture are historical
  and not reusable elsewhere)

## What you need to do

1. Most packets are noise. A handful are fragments of a hidden message.
2. **The order packets appear in the file is not the order they
   belong in.** Reassemble using each fragment's own sequence
   information, not file position.
3. Once reassembled, you'll have a short blob. It's wrapped in more
   than one layer of encoding — recognize each layer by its character
   set and structure before assuming which one it is.
4. Peel every layer and you'll recover a short piece of text.

## What this unlocks

The hidden message contains a PIN. Hash it the same way the firmware
does (you already have the algorithm from Stage 3) and confirm it
matches the hash you recovered there. If it matches, you now have
every ingredient needed for **Stage 5**.
