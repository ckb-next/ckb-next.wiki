Corsair Protocol
================

What we know so far
-------------------
All packets have a 64 byte payload, padded with zeroes.
- `07` - Write command - does not get a reply from the board.
- `0e` - Read command - gets a reply from the board.

`0e` fields
-----------
The first four bytes of the command are echoed in the response packet.

`0e 01` - Firmware identification. ckb-next only parses from the first 16 bytes.

Example from CKB:
```
0e [Read command]
01 [Firmware information]
<62 zero bytes>
```

Example response from an M65 Pro RGB:
```
[First four bytes of command:]
0e [Read command]
01 [Firmware information]
00 [Zero bytes from command]
00
01 [???]
01
00
01 
06 [Firmware version low byte]
02 [Firmware version high byte]
04 [Bootloader version low byte]
00 [Bootloader version high byte]
1c [Corsair USB Vendor ID low byte]
1b [Corsair USB Vendor ID high byte]
2e [Corsair USB Product ID low byte]
1b [Corsair USB Product ID high byte]
01 [Poll rate in milliseconds]

<A lot more data, that we're still figuring out>
```