# Format Specification

The `.flo` binary format, reverse-engineered from Automate 1.53.2 (decompiled classes `Q3.c`/`Q3.d`/`Q3.f`/`Q3.g`, `AbstractStatement`, `Action`).

## File header

```
int32 BE   magic = 0x4c41466c  ("LAFl")
int16 BE   version              (observed: 114)
varint     next statement id    (signed zigzag LEB128, 64-bit range)
uvarint    block count N
N x OBJECT top-level blocks     (see Object encoding below)
```

## Varint encoding

- **uvarint**: standard LEB128 — 7 bits of value per byte, low-to-high, high bit (`0x80`) set on every byte except the last.
- **svarint**: zigzag-encoded uvarint.
  - `zigzag_encode(n) = (n << 1) ^ (n >> 63)` (arithmetic shift, so negative numbers map to odd values)
  - `zigzag_decode(n) = (n >> 1) ^ -(n & 1)`
- Fixed-width integers, longs, shorts, floats, and doubles are **not** varint-encoded — they're raw **big-endian** bytes at their natural width (`int32`, `int16`, `float64`, etc).
- Strings use Java's `writeUTF` convention in this format's mode: `uvarint byte-length` + UTF-8 bytes. Plain ASCII (package names, URLs, etc.) is just length-prefixed raw ASCII.

## Object encoding

Every non-primitive field in the format — every block, every expression literal, every variable reference — is serialized as an **OBJECT**:

```
svarint type_id
  type_id == 0   -> null
  type_id  < 0   -> back-reference: index = -type_id - 1 into the flat list
                    of previously-written objects, in first-seen order,
                    0-indexed
  type_id  > 0   -> first time this object is seen: append it to the
                    seen-list, then dispatch to that type's own field
                    writer/reader
```

This is a proper **object graph**, not a tree or a flat list — the back-reference mechanism is what lets a flow loop (a block's `onComplete` or a `Decision`'s `onPositive`/`onNegative` pointing back to an earlier block in the same flow, rather than only ever pointing forward). It also means identical literal values (e.g. the same package name string passed to two different blocks) get interned and written once, then referenced — see the [[Reverse Engineering Notes]] page for a bug this caused early on when the writer didn't dedupe by value.

## The common block header

Every block (`AbstractStatement` subclass) starts with the same three fields:

```
AbstractStatement header:
  svarint statementId
  svarint cellX
  svarint cellY
```

`cellX`/`cellY` are **grid coordinates in the flowchart editor view**, not pixels — each unit is one small grid square. There is no auto-layout: packing sequential blocks at consecutive integers (0, 1, 2, ...) draws their cards overlapping on screen. Leave a gap of about 6 units between sequential blocks for a readable layout (see any fixture in `tests/fixtures/` for the convention this library uses).

After the header, most blocks are one of two shapes:

- **`Action`** subclasses add a single `onComplete` OBJECT field — a pointer to the next block in sequence (or `null` to end the flow).
- **`Decision`** subclasses (conditionals/triggers, e.g. `CarModeEnabled`, `WifiNetworkConnected`) have **no** `onComplete`. Instead they add `onPositive`/`onNegative` OBJECT fields — two separate branches, one taken when the condition is true, one when false.

Each block type then adds its own specific fields after that — see [[Block Reference]] for the exact layout of every supported block.

## Literal / expression wrapper types

Field values that aren't plain block references are themselves OBJECTs of small wrapper types:

| type_id | class | wire shape |
|---|---|---|
| 106 | `K3.W` (string literal) | `uvarint length + UTF-8 bytes` |
| 104 | `K3.J` (double literal) | raw 8-byte big-endian double, **no length prefix** |
| 102 | `I3.l` (variable reference) | plain UTF name (same wire shape as a string literal, but a distinct type — used for variable-name fields, e.g. `VariableAssign`'s target variable, and every block's `var*` output fields) |
| 25 | `java.lang.String` | raw String object, distinct from the `W` wrapper; not needed by any block this library currently writes |

## Why FlowBeginning is special

`FlowBeginning` (type 1072) is the flow's entry point and is always the sole top-level block written to the file (block count N is almost always 1) — everything else is reachable by following `onComplete`/`onPositive`/`onNegative` chains from it, exactly like a real Automate-exported flow. It adds, after the standard `AbstractStatement` + `Action` fields:

```
UTF   title              (possibly empty)
byte  hidden              (version >= 66 gate, always true at version 114)
byte  parallel
OBJECT varPayload         (usually null)
OBJECT varFiberUri        (version >= 43 gate, always true at version 114; usually null)
```

See [[Block Reference]] for every other block's exact field list.
