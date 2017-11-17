# Corsair Version 2 Protocol

## Guidance

If bytes are omitted from the response, it means that we don't think they matter.
If we aren't sure what a command's sibling does, we'll put the command used in ckb in (brackets).

## What we know so far

All packets have a 64 byte payload, padded with zeroes.
- `07` - Write command - does not get a reply from the board.
- `0e` - Read command - gets a reply from the board.

## `0e` fields

The first four bytes of the command are echoed in the response packet.

### `0e 01` - Firmware identification. ckb-next only parses from the first 16 bytes.

Example response from an M65 Pro RGB:
```
[First four bytes of command:]
0e [Read command]
01 [Firmware information]
00 [Invalid bytes here from the host are accepted and ignored]
00 [Invalid bytes here from the host are accepted and ignored]
01 [???]
01 [???]
00 [???]
01 [???]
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

### `0e 13` - Mouse-related functions (we think)

### `0e 13 02` - Mouse DPI.

There are six mouse DPI modes - sniper mode at 0, and 5 user-selectable modes from 1-6.

### `0e 13 02 00` - Mouse DPI indicator mode - note this is not the same as the DPI mode.

Example response:
```
0e [Read command]
13 [Mouse]
02 [DPI]
00 [DPI Indicator mode]
02 [User mode 2]
```

### `0e 13 02 01` - Mouse DPI mode.

Example response:
```
0e [Read command]
13 [Mouse]
02 [DPI]
01 [DPI Mode]
02 [User mode 2]
```

### `0e 13 03 00`, (`0e 13 03 01`) - Mouse lift height.

There are 4 lift height modes, from Low at 1 to High at 5. Anything outside this range should be accepted, but assumed to be Low.

Example response:
```
0e [Read command]
13 [Mouse]
03 [Lift height]
01 [??? - the mouse accepts 0 and 1, but doesn't reply to anything outside of that]
02 [Medium lift height]
```

### `0e 13 04 00`, (`0e 13 04 01`) - Mouse angle snap.

Mouse angle snap is either off (0) or on (1).

Example response:
```
0e [Read command]
13 [Mouse]
04 [Angle snap]
01 [??? - the mouse accepts 0 and 1, but doesn't reply to anything outside of that]
00 [Angle snap is off]
```

### `0e 13 05 00`, (`0e 13 05 01`) - DPI enabled bitmask.

Returns a bit mask of all enabled DPI settings, where the Nth bit is set if the Nth DPI setting is enabled.

Example response:
```
0e [Read command]
13 [Mouse]
05 [DPI bitmask]
01 [??? - the mouse accepts 0 and 1 but doesn't reply to anything outside of that]
3f [All six DPI modes are enabled]
```