# M890 Contact Probing Guide

This document defines how to use the custom `M890` command in this firmware fork.

`M890` is intended for the Ink Robot rig (contact loop on `Z_MIN`), not stock Prusa probing.

## What `M890` does

`M890`:

1. Probes a host-specified XY rectangle using contact detection on `Z_MIN`.
2. Fits a best-fit plane from sampled contact points.
3. Writes plane deltas into the existing 7x7 Mesh Bed Leveling (MBL) table.
4. Enables MBL (`mbl.active = 1`) for subsequent moves.

It reports:

- `IR_PROBE_REF_Z:<value>`
- `IR_PROBE_RMS:<value>`

## Command Syntax

```gcode
M890 X<x> Y<y> W<w> H<h> [N<n>] [Z<minZ>] [C<samples>] [R<retract>]
```

### Parameters

- `X` (required): rectangle lower-left X in mm.
- `Y` (required): rectangle lower-left Y in mm.
- `W` (required): rectangle width in mm, must be `> 0`.
- `H` (required): rectangle height in mm, must be `> 0`.
- `N` (optional): probe grid per axis. Allowed: `3`, `5`, `7`. Default: `5`.
- `Z` (optional): probe safety floor in mm (firmware will not command below this while searching). Default: `20`.
- `C` (optional): contact samples per point. Allowed: `1..10`. Default: `3`.
- `R` (optional): retract in mm after each contact. Allowed: `0..20`. Default: `1`.

## Required Preconditions

- Axes must be homed (`G28 W`) before running `M890`.
- `Z_MIN` contact loop must be wired and reporting correctly (`M119`).
- Requested XY rectangle must stay inside your machine-safe probing area.

If preconditions fail, firmware returns one of:

- `M890 failed: axes not homed`
- `M890 failed: X,Y,W,H required`
- `M890 failed: W/H must be > 0`
- `M890 failed: probe already triggered`
- `M890 failed: probe triggered before descent`
- `M890 failed: probe did not trigger`
- `M890 failed: incomplete sample set`
- `M890 failed: singular plane fit`

## Host/App Startup Sequence (recommended)

All commands should be sent sequentially and each `ok` awaited before the next step.

1. Optional identity check:
```gcode
M115
```

2. Home:
```gcode
G28 W
```

3. Run probing:
```gcode
M890 X60 Y40 W120 H120 N5 Z20 C3 R1
```

4. Verify active mesh:
```gcode
M420
```

5. Start motion job using active MBL compensation.

## API Contract (for host app)

Use line-based serial parsing and treat all responses as asynchronous text events.

### Probing command contract

Request:
```gcode
M890 X60 Y40 W120 H120 N5 Z20 C3 R1
```

Success criteria:
- Command returns `ok`.
- At least one `IR_PROBE_REF_Z:<float>` line is received.
- At least one `IR_PROBE_RMS:<float>` line is received.

Failure criteria:
- Any line containing `M890 failed:` is a hard failure for the cycle.
- Missing `IR_PROBE_REF_Z` / `IR_PROBE_RMS` before `ok` should be treated as failure.

Verification command:
```gcode
M420
```

Expected verification:
- `Num X,Y: 7,7`
- `Measured points:` block with numeric mesh values.

### Hotend fan command contract

This fork adds:

```gcode
M891 S<mode>
```

Modes:
- `S0`: force hotend fan OFF (locked)
- `S1`: force hotend fan ON at full speed (locked)
- `S2`: return hotend fan to firmware automatic control

Success response lines:
- `HOTEND_FAN:FORCED_OFF`
- `HOTEND_FAN:FORCED_ON`
- `HOTEND_FAN:AUTO`

Failure response lines:
- `M891 failed: S required (0=off,1=on,2=auto)`
- `M891 failed: S must be 0,1,2`

## Hotend Fan Start/Stop During Tests

Use the hotend fan (camera cooling fan on this rig) as a dedicated test-lifecycle resource.

Start fan at test start:
```gcode
M891 S1
```

Keep it running for entire test execution.

At test end, choose one:

- Stop immediately:
```gcode
M891 S0
```

- Return to normal firmware control:
```gcode
M891 S2
```

## Regular Fan G-codes (stock behavior)

For clarity, standard fan commands are:

- `M106 S<0..255>`: sets the print/part-cooling fan speed.
- `M107`: turns the print/part-cooling fan off.

In this firmware, those control `FAN_PIN` (print fan path), not the hotend auto-fan path.

The hotend fan (`EXTRUDER_0_AUTO_FAN_PIN`) is normally temperature-managed by firmware and does not have a stock dedicated M-code in this codebase. For deterministic app control of the hotend/camera-cooling fan, use `M891` (`S0/S1/S2`).

## Suggested Profiles

- Fast validation:
```gcode
M890 X60 Y40 W120 H120 N3 Z20 C2 R1
```

- Normal run:
```gcode
M890 X60 Y40 W120 H120 N5 Z20 C3 R1
```

- Higher repeatability (slower):
```gcode
M890 X60 Y40 W120 H120 N5 Z20 C4 R1
```

## App Integration Notes

- Treat any line containing `M890 failed:` as fatal for that cycle.
- Parse and record `IR_PROBE_REF_Z` and `IR_PROBE_RMS` for telemetry.
- `M420` output should show a `7x7` mesh and measured points after successful `M890`.
- Do not use stock `G80` in this workflow on this fork.
- `M106` / `M107` are print-fan commands; use `M891` for hotend fan control on this fork.
