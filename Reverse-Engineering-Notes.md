# Reverse Engineering Notes

How this format was actually figured out, and the process used for every block type added since — useful if you want to extend coverage yourself.

## Why this was necessary

Automate's `.flo` format has no public specification. It's a custom binary object-graph serializer (see [[Format Specification]]), and the developer (LlamaLab) has stated there's no plan for a documented export/import spec. A `.flo` file **looks** simple enough to hand-craft by guessing at the bytes — it isn't. Early attempts at hand-crafting one (before this project existed) produced files that looked structurally plausible and passed naive self-checks, but Automate rejected every one of them with "Failed to read flow." Guessing doesn't work; you need ground truth.

## Getting ground truth

Two independent sources of ground truth, used together:

### 1. Decompile the real APK

```bash
# jadx: produces (mostly) readable Java from the dex bytecode
jadx -d jadx-out Automate_<version>.apk

# apktool: produces smali + decoded resources/manifest — useful when
# jadx's decompilation of a method is unclear or looks wrong (ProGuard
# obfuscation sometimes confuses jadx's higher-level reconstruction more
# than it confuses a straight smali read)
apktool d Automate_<version>.apk -o apktool-out
```

The serializer classes are `Q3.c` (reader), `Q3.d` (writer), and `Q3.g` (the giant type-id registry — a ~500-entry array mapping numeric type IDs to block/expression classes). Block classes themselves live under `com.llamalab.automate.stmt.*` and are **not** name-obfuscated (only their internal field/method names are), so `AppKill.java`, `FlowBeginning.java`, etc. are directly findable and readable.

Trace each block's exact field write order through its inheritance chain (`AbstractStatement` → `Action`/`Decision` → intermediate classes like `IntentAction`/`IntermittentAction`/`LevelDecision` → the concrete block).

### 2. Cross-check against the live app

Source reading alone isn't enough — inheritance chains and `if version >= N` migration gates are easy to misread, and confirming against the real running app catches mistakes before they cost you a failed real-device test. On an emulator (or real device) with Automate installed:

- Search the block picker for the block's likely UI name and open its real edit screen — the on-screen field order should match your source reading. This is how `ActivityStart`'s field order (Package, Activity class, Action, Data URI, MIME type, Category, Extras, Flags) was confirmed to match `IntentAction.r()`/`t()` exactly.
- Search the block picker for related keywords when you're not sure a block exists at all — this is how it was established that **there is no dedicated Android Auto / projection / headunit block** anywhere in Automate (searching "car"/"auto"/"usb" turns up nothing Android-Auto-specific, and neither does `strings.xml`), which redirected the search to `CarModeEnabled` instead — the actual mechanism Automate uses to detect Android Auto connecting.
- Drive the emulator via plain `adb shell input tap`/`uiautomator dump`, or screenshot with `adb exec-out screencap -p` and read the image directly.

### 3. The authoritative check: real-device import

Neither source-reading nor UI-matching alone proves a generated file is *actually valid* — only the real app parsing it does. Every block in this library was verified by generating a minimal flow using it, then using the same technique as `tests/emulator.py`'s `import_flow()`: push the file, fire the `FlowImportActivity` VIEW intent, and read Automate's own response (`Import "..." flow?` vs `Failed to read flow`). A block isn't "done" until this passes — see [[Testing]] for how this is wired into the test suite.

## A bug this process caught

Early on, the writer's object-graph deduplication (see [[Format Specification]]#object-encoding) was keyed by Python object identity (`id(obj)`), not by value. Two separate `StringExpr("com.example.targetapp")` instances — one built for an `ActivityStart` block, one for an `AppKill` block, both holding the identical string — were written out as two full separate objects instead of the second one being a back-reference to the first. The real Automate-exported sample this was diffed against used a back-reference; the freshly-generated one didn't, so it diverged from the known-good byte pattern. Fixed by making literal wrapper types (`StringExpr`, `DoubleExpr`) dedupe by `(type, value)` instead of by identity, matching what real Automate exports actually do.

## Extending to a new block type

1. Pick a block, find its class under `com/llamalab/automate/stmt/` in the jadx output.
2. Trace its exact field read/write order through its full inheritance chain — reuse the base-class patterns already documented (`AbstractStatement` header, `Action.onComplete`, or `Decision`'s `onPositive`/`onNegative`).
3. Cross-check field order/labels against the live app's real edit screen for that block.
4. Create `automate_flo/blocks/<snake_case_name>.py` with the new `Block` subclass, following an existing block of the same category (`Action`/`Decision`/`IntermittentAction`/`IntermittentDecision`/`LevelDecision`, defined in `automate_flo/base.py`) as a template — inherit from the matching base and implement only `write_fields`/`read_fields` for this block's own extra fields; the inherited chain handles the header and whatever the category already covers (onComplete, onPositive/onNegative, continuity, minLevel/maxLevel/varLevel). Register it: add the import + entry to `ALL_BLOCKS` in `automate_flo/blocks/__init__.py`, and add its name to the import lists in `automate_flo/__init__.py`. Add a one-line index entry (type id, class name, file path) to `automate_flo/format.py`'s module docstring (this is also the source of truth [[Block Reference]] is written from) — full field-layout detail and reverse-engineering notes live in the new block file's own docstring, not in format.py.
5. Build a minimal real flow using the new block, verify it via real-device import (step 3 above / [[Testing]]).
6. Tests live next to source, not in a separate directory: save the verified bytes as `automate_flo/blocks/<snake_case_name>.flo`, and add both a byte-exact round-trip test and a device-import test (using the `import_flow_fn` fixture from the repo-root `conftest.py`) to `automate_flo/blocks/test_<snake_case_name>.py` — follow an existing block's test file as a template. Only the handful of cross-cutting multi-block flow tests that don't belong to any single block still live in `tests/`.

Automate has 423 block types in total — this library currently covers 100 (see [[Block Reference]]). There's no shortcut past this per-block process; it's what makes every supported block actually trustworthy rather than a plausible-looking guess.
