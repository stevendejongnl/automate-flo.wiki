# automate-flo

A reverse-engineered, pure-Python reader/writer for [LlamaLab Automate](https://llamalab.com/automate/)'s `.flo` flow file format.

No public spec or parser for this format existed anywhere before this project. It was reverse-engineered by decompiling the Automate APK (1.53.2) with `jadx`, tracing the serializer classes, and — critically — cross-checking every result against a real Automate install on a live Android emulator. Nothing here is guessed; every block type documented was actually imported and accepted by the real app before being counted as done.

## Pages

- **[[Format Specification]]** — the binary format itself: header, varint encoding, object-graph structure, how strings and literals are encoded.
- **[[Block Reference]]** — every supported block type, its Automate UI name, type ID, and exact field layout.
- **[[Usage Guide]]** — how to use the library to build and write `.flo` files in Python.
- **[[Testing]]** — how the pure round-trip tests and the real-device emulator tests work, and how to run them yourself.
- **[[Reverse Engineering Notes]]** — the methodology used to figure this all out, for anyone extending coverage to more block types.

## Quick links

- [Source repository](https://github.com/stevendejongnl/automate-flo)
- [automate_flo/format.py](https://github.com/stevendejongnl/automate-flo/blob/main/automate_flo/format.py) — the actual implementation, including a detailed module docstring that's the ground-truth source for the [[Format Specification]] and [[Block Reference]] pages
