# Simple Heating Blueprint for Home Assistant

## Overview

**Simple Heating** is a Home Assistant automation blueprint that implements a **time-based heating controller** with support for:

- Weekly schedules with multiple Comfort time ranges per day
- Comfort / Eco / Off modes
- A seasonal heating-off period (date-based, recurring yearly)
- Manual overrides via `input_select` or, optionally, the thermostat's setpoint
- Precise, timer-driven scheduling without polling

The blueprint is designed to be **predictable, deterministic, and extensible**, making it suitable for developers who want a clean and transparent heating control logic.

---

## Key Concepts

### Mode-Based Control

The heating system is controlled indirectly via an `input_select` helper with three states (plus an optional fourth):

- **Comfort** → Heating on with Comfort temperature
- **Eco** → Heating on with Eco temperature
- **Off** → Heating completely disabled
- **Manual** (optional) → Heating on with whatever setpoint the thermostat
  has (see Manual Mode)

The automation ensures **one-way synchronization**:

- Changes to the `input_select` immediately update the thermostat
- Scheduled logic updates the `input_select`, not the thermostat directly
- Only with the `Manual` option, setpoint changes on the thermostat are
  mapped back to a mode of the `input_select`

This separation allows:

- Manual overrides
- External automations or UI controls
- Easy debugging

---

### Timer-Driven Scheduling

Instead of using time or time_pattern triggers, this blueprint uses a **single timer entity**:

- The timer always represents the *next relevant state change*
- When the timer finishes, the schedule is recalculated
- The timer duration is dynamically computed

Advantages:

- No polling
- Minimal triggers
- Exact transitions, even across midnight
- Easy pause/resume behavior

---

## Features

### Weekly Schedule

- Individual schedule per weekday (Monday–Sunday)
- Multiple Comfort time ranges per day
- Outside defined ranges, Eco mode is active
- Empty day schedules default to Eco mode
- Start is inclusive, end exclusive
- An end at or before the start ends on the next day: `22:00–02:00` runs
  into the next morning, `00:00–00:00` (or e.g. `08:00–08:00`) covers 24 hours.
  Earlier versions ignored ranges that cross midnight, so check existing
  schedules for such entries
- Overlapping or adjacent ranges are merged into one Comfort block

Example logic:

- 06:00–08:00 → Comfort
- 08:00–17:00 → Eco
- 17:00–22:00 → Comfort
- 22:00–06:00 → Eco

---

### Seasonal Heating-Off Period

- Optional: leave start or end date empty to disable it
- Configurable start and end dates
- **Year is ignored** → period repeats every year
- Correctly handles year-crossing ranges (e.g. Oct–Mar)
- During this period:
  - Mode is forced to `Off`
  - Thermostat HVAC mode is set to `off`
  - Schedule logic is suspended

---

### Manual Overrides

- Changing the `input_select` manually:
  - Immediately updates the thermostat
  - Does **not** break the schedule
- An override lasts until the `plan_timer` finishes, which is normally the
  schedule's next mode change. When the timer finishes, the scheduled mode is
  always written
- With `override_duration` set, changing to `Comfort` or `Eco` against the
  schedule (or to `Manual`, see Manual Mode) moves the timer so the override
  ends after that many minutes, at the latest at the next schedule change.
  If the schedule has no upcoming change and the timer is idle, the override
  starts the timer for `override_duration`. Changing to `Off` or to the
  scheduled mode moves the timer back to the next schedule change or leaves
  it idle when there is none. Adjusting a running timer with `timer.change`
  preserves its running duration so the override can be postponed (see
  Postponing). A paused timer gives the override no time limit
- Postponing: `automation.trigger` on this automation with
  `variables: {postpone: true}` (e.g. the card's tap) moves the timer's end by
  `override_duration`, capped by how much time can be added to the running
  timer. With a constant schedule, this restores the full override duration
  from the time of the request. Without room, with a paused timer or with
  `override_duration` at 0 nothing happens; the trace shows the reason. A
  plain "Run" of the automation reapplies the schedule
- Resetting the timer (`timer.start` on a running timer, e.g. the card's
  double tap) reapplies the schedule immediately
- If the current mode differs from the schedule on reload, it stays in
  effect until the existing timer finishes or you use **Run**. If the timer
  is idle, a reload schedules the next transition when one exists. A reload
  leaves a paused timer and its current mode alone
- A Home Assistant restart with an idle timer reapplies the schedule, so an
  override does not survive it
- Without the `Manual` option, changing the thermostat's setpoint directly is
  not corrected: the thermostat is only updated when the `input_select`
  changes state, so a manual setpoint stays until the next mode change (see
  Manual Mode). Changing the thermostat's HVAC mode directly is not
  corrected, with one exception: with the `Manual` option, a device switched
  off directly that reports a numeric frost setpoint (e.g. 21 °C → off with
  5 °C) gets that setpoint mapped to `Manual`, which switches the heating
  back on (see Manual Mode)

---

### Manual Mode

Opt-in: add the option `Manual` to the `input_select`. Without it nothing
changes and setpoint changes are ignored.

- Every change of the thermostat's setpoint counts, whatever its source (the
  card, the knob on the device, other automations). The setpoint is read when
  the automation runs; a setpoint that isn't a number (e.g. while the
  thermostat is off) is ignored
- A thermostat that appears, becomes `unavailable`/`unknown` or comes back
  from it (e.g. a TRV reconnecting with its stored setpoint) is not a
  setpoint change and is ignored. Neither is a setpoint appearing where
  there was none, e.g. a thermostat that reports no setpoint while off and
  is switched on directly on the device (HVAC mode changes on the device
  aren't corrected). A device switched off directly that reports a numeric
  frost setpoint instead (e.g. 21 °C → off with 5 °C) is a setpoint change:
  it selects `Manual`, which switches the heating back on. No grace period
  applies, as the `input_select` didn't change
- In every mode (including `Off` and `Manual`) the setpoint selects a mode:
  - Comfort temperature → `Comfort`
  - Eco temperature → `Eco`
  - If both temperatures are equal: the scheduled mode if it is `Comfort` or
    `Eco`, otherwise `Comfort`
  - Anything else → `Manual`
  - A setpoint equal to the temperature of the current `Comfort`/`Eco` mode
    changes nothing
- Setpoints count as equal within 0.01 °C
- `Manual` keeps the thermostat's setpoint and sets the HVAC mode to `heat`,
  also from `Off` and during the heating-off period. Selecting `Manual`
  directly on the `input_select` does the same
- `Manual` is always an override, as the schedule never resolves to it. With
  `override_duration` set it ends after that many minutes, at the latest at
  the next schedule change; otherwise it lasts until the timer finishes
  (during the heating-off period: until the period ends). A further manual
  setpoint while in `Manual` moves the end to at least `override_duration`
  from now, never earlier than the current end and never past the next
  schedule change. With a paused timer, `Manual` has no time limit
- `Comfort`/`Eco` selected from the setpoint follow the rules above: against
  the schedule they are a timed override, the scheduled mode moves the timer
  back to the next schedule change
- When the override ends, the scheduled mode is written and its temperature
  restored (during the heating-off period: `Off`). Postponing, resetting,
  reloads and restarts work as for any other override
- A knob turned quickly (e.g. Eco 18 past 21 to 22) may select several modes
  in a row before the automation acts on them. Only the mode the
  `input_select` still has is applied to the thermostat and the timer, and a
  mode selected from the setpoint while the thermostat heats doesn't write
  the setpoint back, so it ends in the mode matching the final setpoint. If
  the thermostat is off (or in another HVAC mode such as `auto`), the
  selected `Comfort`/`Eco` switches it to `heat` and still writes its
  temperature, so e.g. 18 → 21 → 21.5 turned quickly in `Off` may end at 21
- Setpoint changes within `setpoint_grace_period` seconds (0–300, default
  30) after the `input_select` last changed are ignored, so the automation's
  own writes and devices that report them late don't count as manual changes.
  Only changes after which the automation writes the thermostat start it (by
  you, the schedule, a reset, other automations). A mode the automation
  selected itself from the setpoint while the thermostat was heating doesn't,
  so a knob turned step by step (Eco 18 → 18.5 → … → 21) passes `Manual` and
  ends in `Comfort`. To tell them apart, the automation selects that mode a
  second time, which only updates the helper's `last_reported`. Anything
  else that writes the already active option therefore ends a running grace
  period early: the card's button of the active mode, another automation
  selecting it, reloading the `input_select` helpers or saving the helper in
  the UI without a change, `homeassistant.update_entity` on it. If that
  happens right after a mode change, before the automation has acted on it,
  that mode's temperature isn't written either and the setpoint stays until
  the next mode change
- A setpoint change ignored by the grace period is checked again once the
  setpoint has stayed unchanged for `setpoint_grace_period` seconds (so up
  to twice the grace period after the mode change), with the setpoint at
  that time and the rules above. Nothing happens if the setpoint fits the
  current `Comfort`/`Eco` mode by then, e.g. after the device reported the
  automation's own write in steps. Not re-checked: changes in `Off` (a
  device switched off may report a frost setpoint late), changes superseded
  by another mode change in the meantime, and pending re-checks across an
  automation reload or Home Assistant restart
- Selecting `Manual` directly while the device reports its stored setpoint
  late (within the grace period) lets the re-check extend the override, so
  it may last up to twice the grace period longer than `override_duration`
- Any device report arriving later than the grace period counts as a
  setpoint change and may briefly select another mode or start an override,
  e.g. slow battery TRVs reporting the automation's own write or an
  intermediate value late. Devices that report a numeric frost setpoint when
  switched off (e.g. 5 °C) that late get it mapped to `Manual`, which
  switches the heating on, also during the heating-off period. For such
  devices raise `setpoint_grace_period` above the device's delay

---

## Inputs

### Required Entities

| Input | Description |
| ----- | ------------ |
| `thermostat` | Climate entity to control |
| `state_helper` | `input_select` with options: `Comfort`, `Eco`, `Off` and optionally `Manual` (see Manual Mode) |
| `plan_timer` | Timer entity used for scheduling |

### Manual Override

| Input | Description |
| ----- | ------------ |
| `override_duration` | Minutes a manual `Comfort`/`Eco`/`Manual` change lasts (0 = until the timer finishes) |
| `setpoint_grace_period` | Seconds (0–300) after a mode change during which setpoint changes are ignored (default 30, 0 = no guard); mode changes selected from the setpoint don't start it; ignored changes are re-checked once the setpoint has been stable that long (not in `Off`); only used with the `Manual` option |

### Temperatures

| Input | Description |
| ----- | ------------ |
| `heat_temp` | Target temperature for Comfort mode |
| `eco_temp` | Target temperature for Eco mode |

### Heating-Free Period

| Input | Description |
| ----- | ------------ |
| `off_start` | Start date of heating-off period (MM-DD used) |
| `off_end` | End date of heating-off period (MM-DD used) |

Both dates are optional. Leave either empty to disable the heating-off period.

### Weekly Schedules

Each weekday accepts:

- A list of `{ start, end }` time objects
- Zero or more entries
- Multiple Comfort windows per day

---

## Dashboard Card

[`thermostat_card.yaml`](thermostat_card.yaml) contains an example thermostat
card with two extra rows:

- **Schedule on/off**: pauses or starts the `plan_timer`. Switching it back
  on recalculates the schedule, so edits made while it was paused take effect
- **Next transition**: the middle button shows when the next transition is due
  - Tap: adds up to `override_duration` to the remaining time on the running
    timer. With a constant schedule, this restores the full override duration
    (see Manual Overrides). Requires `override_duration` > 0
  - Double tap: resets it to the schedule (asks for confirmation)
- **Mode**: selects `Eco`, `Comfort` or `Off` on the `state_helper`. There
  is no `Manual` button: changing the card's setpoint selects `Manual` (see
  Manual Mode)

The schedule button labels and confirmation prompts are in German
(`Automatik AN` / `Automatik AUS`).

The card requires
[Custom Card Features](https://github.com/Nerwyn/custom-card-features),
which can be installed through [HACS](https://hacs.xyz/):

1. Open HACS and search for **Custom Card Features**
2. Download it and reload the browser
3. Add a new card to your dashboard, switch to the YAML editor and paste the
   contents of `thermostat_card.yaml`
4. Replace the entity IDs with your own:
   - `climate.tze200_hvaxb2tc_ts0601` → your `thermostat`
   - `timer.wohnzimmer_thermo_plantimer` → your `plan_timer`
   - `input_select.wohnzimmer_thermo_voreinstellung` → your `state_helper`
   - `automation.thermostatplan_wohnzimmer` → the automation created from this
     blueprint

---

## Internal Logic Breakdown

### Trigger Types

1. **Timer finished**
   - Recalculate desired mode and schedule next transition
   - Set the `input_select` to the scheduled mode if it differs, which ends
     any manual override

2. **Timer restarted** (e.g. `timer.start` called on a running timer)
   - Same as timer finished

3. **State helper changed**
   - Skipped if the `input_select` has changed again before the run executes,
     even back to the same mode; the run of the newer change does the work
   - Immediate thermostat update (`Manual` only sets the HVAC mode to `heat`;
     a mode selected from the setpoint while the thermostat heats doesn't
     write the setpoint)
   - With `override_duration` set, move a running timer to the override's end
     or start an idle timer when the schedule has no upcoming change (see
     Manual Overrides)

4. **Thermostat setpoint changed** (only with the `Manual` option)
   - Ignored if the thermostat appears, becomes or comes back from
     `unavailable`/`unknown`, the setpoint appears from none, the setpoint
     isn't a number, the `input_select` changed within the grace period
     (except by this trigger) or the setpoint matches the current mode
   - Otherwise select the matching mode (see Manual Mode), which runs the
     state helper branch
   - Already in `Manual`: with `override_duration` set, extend the override's
     end or start an idle timer when the schedule has no upcoming change

5. **Thermostat setpoint unchanged for the grace period** (only with the
   `Manual` option and a grace period > 0)
   - A state trigger with `for`, so no run waits in the queue
   - Only if the setpoint changed within the grace period after the
     `input_select` last changed (not by this automation's mapping), the
     `input_select` isn't `Off` and the setpoint doesn't fit the current
     `Comfort`/`Eco` mode
   - Then handled like a setpoint change

6. **Home Assistant start with an idle timer**
   - The timer chain is broken (e.g. not restored, or expired while HA was down)
   - Recalculate, schedule next transition and set the `input_select` to the
     scheduled mode if it differs

7. **Automation reloaded with an active or idle timer**
   - Preserve a valid mode that differs from the current schedule and keep
     its running deadline. With an idle timer, schedule the next transition
     if there is one
   - If the mode matches the schedule, update the timer from the current
     schedule
   - A paused timer is left alone

8. **Postpone** (`automation.trigger` with `variables: {postpone: true}`)
   - Move the running timer's end by `override_duration`, clamped to the
     timer's running duration
   - Stop without a change if the timer isn't running, there is no room or
     `override_duration` is 0

9. **Run manually**
   - Apply the current schedule and replace any override deadline with the
     next schedule transition

Runs are queued (`mode: queued`) with `max: 50` instead of the default 10
(the running run plus up to 49 waiting), as every setpoint report queues one
and a burst of reports must not drop a later trigger such as the timer
finishing.

---

### Decision Flow (Schedule Evaluation)

1. Check if current date is within heating-off period
   - If yes → `Off`
2. Load the Comfort ranges of yesterday (they may still run), today and the
   next 7 days, merged across days
3. If current time is within a merged Comfort block → `Comfort`
4. Otherwise → `Eco`

---

### Next Timer Calculation

Depending on the active mode, the next timer target is:

- **Comfort** → end of the current merged Comfort block, which may lie on
  a later day (e.g. `20:00–00:00` followed by `00:00–06:00`)
- **Eco** → next Comfort start within the next 7 days (the last day looked
  at is today's weekday next week)
- **Off** → end of heating-off period (midnight after the end date);
  Comfort ranges are ignored

In every mode, the next start of the heating-off period is added as a
candidate. Off-period boundaries are the next yearly occurrence of the
configured MM-DD, so the configured year has no effect.

The timer is set for the nearest future schedule boundary or an earlier
override deadline. A schedule that is Comfort around the clock is
re-evaluated after 8 days. If there are no Comfort ranges and no heating-off
period, the timer runs only for timed overrides.

The schedule resolver (`resolve(timestamp)`) computes the scheduled mode
and the next transition from the current time and configured inputs.

---

## Design Decisions

### Why `input_select` Instead of Direct Control?

- Enables manual overrides
- Allows integration with other automations
- Decouples decision logic from hardware control

### Why a Single Timer?

- Prevents race conditions
- No duplicated logic
- Lower system load
- Clear execution points

### Why Ignore the Year in Heating-Off Period?

- Enables recurring seasonal behavior
- Avoids yearly reconfiguration
- Simplifies logic for long-term setups

---

## Limitations & Assumptions

- Thermostat supports:
  - `hvac_mode: heat`
  - `hvac_mode: off`
  - `set_temperature`
- No support for:
  - Cooling
  - Multiple climate entities
  - Per-day temperature overrides
