# Bank layout

```
80-88: code, tables
89-8C: SPC data
8D-91: sprite tilemaps
92-94: level data?
95: solidity properties?
96-97: metablock defs?
98-99: block mappings?
9A-AA: compressed gfx/data
AB-AF: uncompressed gfx
```

The game primarily keeps the DBR in bank 86, although data is also contained in banks 84 and 85.

# Compression

The game uses a simple compression scheme with no lookback. It operates on 8-byte chunks:

```
code: u8
const: u8
payload: u8[] (ranges from 0-7)

code is a bitmask; from left to right, if a bit is set, it reads from payload, otherwise uses the constant
e.g.:
db %01000001
db $aa
db $55, $33
output:
$aa, $55, $aa, $aa,
$aa, $aa, $aa, $33
```

In addition, the decompressor contains checks on whether to yield during execution, so it can save the compressor state and resume later.

The `$FF` code is not used, as it is more efficient to use `$7F`, and it may be reserved for a special opcode (such as backwards-compatible lookback implementation).

# Runtime Level Format

Block data is contained at $7E2000, in 16x16 chunks (256x256px regions).

# Compressed Level Format

Level data is stored as 32x32 metablocks, decompressed via (presumably) `sub_80BAD7`.