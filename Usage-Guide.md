# Usage Guide

## Install

```bash
git clone https://github.com/stevendejongnl/automate-flo.git
cd automate-flo
uv sync
```

No external dependencies — `automate_flo` is pure Python.

## Building a flow

Every block is a small dataclass-style object. Chain them together with `on_complete` (for `Action` blocks) or `on_positive`/`on_negative` (for `Decision` blocks — see [[Block Reference]] for which is which), then call `write_flow()`.

```python
from automate_flo import (
    FlowBeginning, ActivityStart, Delay, CarModeEnabled, AppKill, write_flow,
)

begin = FlowBeginning(stmt_id=1)
start = ActivityStart(stmt_id=2, package_name="com.example.targetapp", cell_y=6)
delay = Delay(stmt_id=3, seconds=2.0, cell_y=12)
car = CarModeEnabled(stmt_id=4, cell_y=18)
kill = AppKill(stmt_id=5, package_name="com.example.targetapp", cell_x=4, cell_y=24)

begin.on_complete = start
start.on_complete = delay
delay.on_complete = car
car.on_positive = delay   # still connected -> keep polling
car.on_negative = kill    # disconnected -> stop the app

data = write_flow([begin, start, delay, car, kill], next_id=5)
open("my-flow.flo", "wb").write(data)
```

Import the resulting file in Automate via **Flows → the "+" menu → Import**, or by opening it directly from a file manager (Automate registers a `VIEW` intent filter for `*.flo` files).

### `cell_x` / `cell_y`

These are flowchart-editor grid coordinates, not pixels, and there's no auto-layout — see [[Format Specification]] for details. Leave a gap of about 6 units between sequential blocks so cards don't overlap when you open the flow in the editor.

### `stmt_id`

Each block needs a unique statement ID within the flow (plain sequential integers starting at 1 are fine — see every fixture in `tests/fixtures/`). The file header's `next_id` value passed to `write_flow()` should be at least as large as the highest `stmt_id` used.

## Reading a flow

```python
from automate_flo import parse_flow, describe

data = open("some-flow.flo", "rb").read()
parsed = parse_flow(data)

print(f"version={parsed['version']} next_id={parsed['next_id']}")
print(describe(parsed["blocks"]))
```

`parse_flow()` returns the full object graph with real Python object identity preserved — a block's `on_complete`/`on_positive`/`on_negative` are direct references to other parsed block objects (including loops, via the format's back-reference mechanism — see [[Format Specification]]), not string IDs you have to resolve yourself.

## What's supported

13 block types today — see [[Block Reference]] for the full list and exact field layouts of each. Enough to build real working flows (state triggers, app start/kill, notifications, SMS, HTTP requests, variable assignment) but Automate has several hundred block types in total. See [[Reverse Engineering Notes]] if you want to add support for more.
