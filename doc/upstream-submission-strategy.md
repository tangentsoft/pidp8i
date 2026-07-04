# Upstream Submission Strategy for pidp8i Changes

This document records findings about how to submit pidp8i-specific changes
upstream to zimh (and potentially Open SIMH), following the pattern already
established by the PIDP10 project.

## The PIDP10 Pattern

The PIDP10 project (a Raspberry Pi PDP-10 front panel replica) has already
landed its changes in the upstream Open SIMH repository at
`https://github.com/open-simh/simh`.  Its approach is the model we should
follow.

Key properties of the PIDP10 upstream integration:

- `PDP10/ka10_pipanel.c` lives directly in the upstream tree.  Its entire
  body is wrapped in `#if PIDP10`, so it compiles to nothing on non-Pi
  platforms and is safe to ship upstream.
- `PDP10/CMakeLists.txt` has an `option(PIDP10 ...)` and conditionally adds
  `ka10_pipanel.c` to the `pdp10-ka` simulator when `PIDP10=1`.
- Panel switch actions (deposit, examine, run, halt, single-step, boot) are
  translated to simulator commands by installing a function as **`sim_vm_read`**:

  ```c
  sim_vm_read = &vm_read;   /* installed in ka10_pipanel.c at startup */
  ```

  `vm_read()` inspects physical switch state and returns command strings such
  as `"run %06o\r"`, `"step\r"`, `"cont\r"`, `"reset all\r"` to the SCP
  command loop.  No changes to `scp.c` are required.

- A small number of `#if PIDP10` guards in `kx10_cpu.c` handle CPU-loop
  concerns (panel variable declarations, a `UPDATE_MI` macro, one register
  entry).  `scp.c` has **zero** PIDP10 guards.

## The sim_vm_read Hook

`scp.c` exposes a set of function-pointer hooks that simulators can install
to customize command processing without patching `scp.c` itself.  The
relevant ones are declared in zimh's `src/SIMH/core/scp.c` at line 439:

```c
char* (*sim_vm_read) (char *ptr, int32_t size, FILE *stream) = NULL;
void (*sim_vm_post) (bool from_scp) = NULL;
CTAB *sim_vm_cmd = NULL;
```

`sim_vm_read` is called in the main SCP command-dispatch loop (line 2929).
When non-NULL it replaces the normal `read_line_p` call, allowing a simulator
to inject synthetic commands from any source — including a physical front
panel.

## Our Current scp.c Approach (and Its Problem)

Our current `scp.c` patches add four `#ifdef PIDP8I` sites:

| Line | What it does |
|------|-------------|
| 251  | `#include <pidp8i.h>`, declare `use_pidp8i_extensions`, `forceILS`, `forceNLS` |
| 2702 | Detect `pidp8i-sim` in `argv[0]`, choose ILS vs NLS, call `start_pidp8i_gpio_thread()` |
| 2891 | Call `stop_pidp8i_gpio_thread()` at exit |
| 2917 | Call `build_pidp8i_scp_cmd()` to inject panel switch commands **before** the `sim_vm_read` call at line 2929 |

The line-2917 site is the problem: we reinvented `sim_vm_read` rather than
using it.  Our injection runs before and independently of the proper hook,
which we never install.

## The Refactor Path

To align with the PIDP10 pattern and make our changes acceptable upstream:

1. **Move `build_pidp8i_scp_cmd()` into `pdp8_pipanel.c`** (or equivalent
   panel source file), renamed as `vm_read()` or similar.  Install it via:

   ```c
   sim_vm_read = &vm_read;
   ```

   This is called from `pdp8_pipanel.c`'s init function, not from `scp.c`.

2. **`scp.c` patch shrinks to three touch-points:**
   - `#include <pidp8i.h>` (line 251)
   - `start_pidp8i_gpio_thread()` call in `main()` (line 2702 area)
   - `stop_pidp8i_gpio_thread()` call at exit (line 2891 area)

3. **Optional further reduction:** if zimh is willing to add generic
   `sim_vm_init` / `sim_vm_cleanup` hooks (analogous to `sim_vm_read`), the
   thread lifecycle calls could move out of `scp.c` entirely, reducing the
   core patch to zero.

## Proposed File Layout for Upstream Submission

Following the PIDP10 pattern directly:

| File | Role |
|------|------|
| `simulators/PDP8/pdp8ms_cpu.c` | Major-State CPU rewrite (our modified `pdp8_cpu.c`) |
| `simulators/PDP8/pdp8_pipanel.c` | Panel hardware: GPIO, ILS/NLS threads, `vm_read()` |
| `simulators/PDP8/CMakeLists.txt` | `option(PIDP8I ...)` + `add_simulator(pdp8-ms ...)` |

The 17 device files (`pdp8_clk.c`, `pdp8_ct.c`, etc.) are shared unchanged
between the stock `pdp8` and new `pdp8-ms` simulator entries.

The stock `pdp8_cpu.c` is restored to the unmodified zimh version; our
Major-State rewrite lives exclusively in `pdp8ms_cpu.c`.

## Preprocessor Convention

Open SIMH/zimh convention is `#if PIDP8I` with `-DPIDP8I=1`, not
`#ifdef PIDP8I` with `-DPIDP8I`.  Changing to `-DPIDP8I=1` is safe: existing
`#ifdef PIDP8I` guards continue to fire when the value is 1.  New code in
`pdp8ms_cpu.c` and `pdp8_pipanel.c` should use `#if PIDP8I`.

## Status

As of 2026-07-04, none of this refactoring has been done.  The integrate-zimh
branch carries the current `scp.c` patch approach.  This document records
the strategy for a future upstream submission effort.
