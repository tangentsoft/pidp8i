# Migrating the SIMH base from Open SIMH to zimh

**Status: integration complete on branch `integrate-zimh`.**

This document records what was done to switch the PiDP-8/I project's SIMH
base from [open-simh/simh][osimh] to [pmetzger/zimh][zimh], and is meant
to be read by whoever does the *next* upstream-fork switch or zimh update.

[osimh]: https://github.com/open-simh/simh
[zimh]: https://github.com/pmetzger/zimh


## Background: how the previous switch (SIMH4 -> Open SIMH) went

In May 2024, branch `open-simh` (merged 2024-05-19) switched from "SIMH 4"
to Open SIMH. That switch was comparatively easy because both forks share
the same flat top-level layout (`scp.c`, `sim_*.c`, `PDP8/pdp8_*.c`, etc.).
The actual work was two commits:

1. `ddbf43ce8f` "Switch from SIMH 4 to Open SIMH" — touched only
   `tools/simh-update.in` (just the upstream git URL).
2. `5862224e2c` "Migration to OpenSimh version 4 works." — touched
   `Makefile.in`, `lib/simh.py.in`, `src/SIMH/scp.{c,h}`, `sim_*.{c,h}`,
   `src/SIMH/PDP8/pdp8_{cpu,fpp,lp,mt}.c`, and added `sim_printf_fmts.h`.

The normal `tools/simh-update`/`tools/simh-bisect` patch-and-reapply
machinery assumes this kind of layout continuity: it clones upstream,
renames our `*.in` template files to match upstream's plain names, diffs
our tree against the *old* upstream commit to get a "pidp8i.patch" of our
local changes, copies the *new* upstream files over ours, and reapplies
the patch.


## Why zimh is a bigger jump than SIMH4 -> Open SIMH

zimh is a **hard fork** of SIMH with a substantially different layout:

- Build system is **CMake**, not the old per-simulator GNU Makefiles.
  pidp8i does not use SIMH's own build system anyway, so this mainly
  affects *which source files exist and where they live*.
- `scp.c` has been split into **9 files** under `src/core/`: `scp.c`,
  `scp_breakpoint.c`, `scp_cmdvars.c`, `scp_context.c`, `scp_expect.c`,
  `scp_expr.c`, `scp_help_engine.c`, `scp_parse.c`, `scp_unit.c`.
  `main()` itself lives in a new `src/core/main.c` that just calls
  `scp_main()`.
- The `sim_*.c` runtime files moved from the flat top level to
  `src/runtime/`, and several new ones were added (see source list below).
- New shared utility code lives in `src/lib/` (`dynstr.c`, `xalloc.c`,
  `string_util.c`) and `src/include/` (headers only, including `c_attrs.h`
  which defines the `FALLTHROUGH` macro).
- The PDP-8 device files moved from `PDP8/` to `simulators/PDP8/`, but the
  set of files is unchanged.
- zimh uses **C99 `stdint.h`/`stdbool.h` types** throughout: `int32_t`
  instead of `int32`, `bool` instead of `t_bool`, `true`/`false` instead
  of `TRUE`/`FALSE`, `const` instead of `CONST`.
- Version/banner changed from `"PDP-8 simulator Open SIMH V… git commit
  id: …"` to `"PDP-8 simulator ZIMH YYYY.M.D"` (CalVer).
- New build dependencies: **PCRE2** (regex support in `scp_pcre2.c`,
  replacing the old optional PCRE1) and a **UUID generation API** (new
  `sim_uuid.c`). See [New package dependencies](#new-package-dependencies).
- License posture: zimh's README says **"Do not contribute material taken
  from github.com/simh/simh unless you are the author."** This doesn't
  affect us (we pull *from* zimh), but is worth noting for contributors.


## What we did

### Directory layout decision

We restructured our `src/SIMH/` to **mirror zimh's source layout**. The
table shows the correspondence between our local paths and zimh's paths in
its own repository.

| Our path (local) | Corresponding zimh path |
|---|---|
| `src/SIMH/core/` | `src/core/` |
| `src/SIMH/runtime/` | `src/runtime/` |
| `src/SIMH/lib/` | `src/lib/` |
| `src/SIMH/include/` | `src/include/` |
| `src/SIMH/simulators/PDP8/` | `simulators/PDP8/` |

This structural mirroring makes future `tools/zimh-update` runs
straightforward: our layout matches zimh's exactly, so filename continuity
is preserved for the patch/reapply machinery.

### Files NOT brought in from zimh

| File | Reason omitted |
|---|---|
| `sim_ether_test.c` | Only needed when `USE_NETWORK` is defined; excluded from `SIM_OBJS` |
| `sim_frontpanel.c` | zimh's own front-panel library; conflicts with our GPIO approach |
| `sim_BuildROMs.c` | ROM-flashing utility; not part of a normal simulator build |
| `sim_slirp.c` | Network slirp backend; optional/networking, not needed |
| `pdp8_dpy.c` | Not in zimh's own `add_simulator` source list either |

### Porting `pdp8_cpu.c`

The file contains pidp8i's Major-State machine rewrite (PR #472 scope)
plus all GPIO/front-panel additions. zimh's type rename (`int32` →
`int32_t` etc.) affected every line, making a naïve diff unreadable.

The approach:
1. Created `tools/zimh-modernize-types` — a Perl filter that applies the
   same type renames (and CRLF→LF normalization) mechanically, so that
   both the old Open SIMH baseline and our rewrite can be normalized to
   the same type style before diffing.
2. Ran `zimh-modernize-types` on trunk's `pdp8_cpu.c` to get
   `ours_modernized.c`.
3. Diffed `ours_modernized.c` against zimh's `pdp8_cpu.c` — only 253
   lines of real structural difference remained:
   - `#include <stdbool.h>` and `#include <stdint.h>` added
   - Comment-column realignment
   - 7× `FALLTHROUGH;` in the EAE group-3 switch
   - `(void)` annotations on unused-parameter functions
   - `bad_dev` made `static`
4. Applied those structural changes to `ours_modernized.c` by hand.

The `FALLTHROUGH` macro is defined in `src/SIMH/include/c_attrs.h`
(included via `pdp8_defs.h` → `sim_defs.h` → `c_attrs.h`). It expands
to `[[fallthrough]]` (C23), `__attribute__((fallthrough))` (GCC/Clang),
or `((void)0)` — suppresses `-Wimplicit-fallthrough`, no functional effect.

### pidp8i source compatibility with zimh types

zimh removed the legacy SIMH type aliases (`uint8`, `uint16`, `uint32`,
`int32`, `int16`, `t_bool`, `TRUE`, `FALSE`) in favour of standard C99
types. `src/SIMH/core/sim_defs.h` no longer defines them.

Any pidp8i source file that includes `sim_defs.h` (directly or via
`pdp8_defs.h`) must use the C99 equivalents. Files updated:

- `src/pidp8i/main.c.in` — run through `tools/zimh-modernize-types`
- `src/pidp8i/gpio-ils.c` — `uint8` → `uint8_t` (3 occurrences)

Also, `src/pidp8i/main.c.in` included `<PDP8/pdp8_defs.h>` using a
relative path that assumed a flat `src/SIMH/PDP8/` layout (made
reachable by trunk's `-I @srcdir@/src/SIMH` flag). After the move to
`src/SIMH/simulators/PDP8/`, that directory is directly in the include
path, so the include is now simply `<pdp8_defs.h>`.

### Porting `scp.c`

zimh split the old `scp.c` into 9 files plus `main.c`. Our pidp8i
additions to the old `main()` were all inside 4 `#ifdef PIDP8I` hunks.
After examining where the code landed in zimh's split:

- **Hunk 1** (system headers and `use_pidp8i_extensions` global) — stays
  in `src/SIMH/core/scp.c`, after the editline/readline `#endif` block.
- **Hunk 2** (argv[0]-based ILS/NLS dispatch and GPIO thread start) — goes
  in `src/SIMH/core/scp.c` inside `scp_main()`, after the arg-parsing loop.
- **Hunk 3** (`stop_pidp8i_gpio_thread()` on exit) — goes in
  `src/SIMH/core/scp.c`, at the cleanup path before `return sim_exit_status`.
- **Hunk 4** (`build_pidp8i_scp_cmd()`) — goes in
  `src/SIMH/core/scp.c` inside `process_stdin_commands()`, before the
  `sim_brk_getact` call.

`src/SIMH/core/main.c` required no changes (it's a 14-line stub that
calls `scp_main(argc, argv)`; all pidp8i logic lives in `scp_main()`).

All typo fixes and `first_arg` improvements from trunk's `scp.c` were
already present in zimh's version (not re-applied).

### `zimh_version.h`

zimh's CMake build generates `zimh_version.h` from
`cmake/zimh_version.h.in`. Since we don't use CMake, we pre-generate it
and check it in at `src/SIMH/core/zimh_version.h`. This file must be
regenerated whenever the zimh baseline commit is bumped — `tools/zimh-update`
does this automatically.

The tracked zimh commit is recorded in `Makefile.in` as `ZIMH_COMMIT`
(full SHA-1) and `ZIMH_VERSION` (CalVer string). The version fields come
from the `set(ZIMH_VERSION_MAJOR/MINOR/PATCH …)` lines in zimh's
`CMakeLists.txt`.

### Build system changes

**`Makefile.in`:**
- Replaced `SGCID`/`SGCTM` (Open SIMH git commit tracking) with
  `ZIMH_COMMIT`/`ZIMH_VERSION`.
- Rewrote `SIM_OBJS` from the old flat 19+18 list to the new
  multi-subdirectory 18+9+3+22 list.
- Replaced `-I @srcdir@/src/SIMH` with five `-I` flags, one per subdir.
- Replaced old PCRE1 conditional with PCRE2 detection via `pkg-config`.
- Added `SIMH_CORE_CFLAGS`, `SIMH_RUNTIME_CFLAGS`, `SIMH_LIB_CFLAGS` for
  `mkadrules`.
- Added `HAVE_UUID_GENERATE` conditional define.
- Changed `LIBS = -lm -ldl -lpthread` to `LIBS = @LIBS@ -lm -ldl -lpthread`
  so autosetup's `cc-check-function-in-lib` can add `-luuid` on Linux.

**`auto.def`:**
- Added `obj/SIMH/core`, `obj/SIMH/runtime`, `obj/SIMH/lib` to the obj-dir
  creation loop.
- Added the four new subdirs to the `mkadrules` call.
- Added `pkg-config --exists libpcre2-8` check (with user-error if absent).
- Added `cc-check-function-in-lib uuid_generate uuid` check (with
  user-error if absent).

**`lib/simh.py.in`:**
- Banner regex updated from `"PDP-8 simulator Open SIMH V.*git commit id:
  [0-9a-f]"` to `"PDP-8 simulator ZIMH [0-9]+\\.[0-9]+\\.[0-9]+"`.

**New tool:**
- `tools/zimh-modernize-types` — Perl filter for type-rename + CRLF
  normalization; used when porting future Open SIMH files onto zimh.


## New package dependencies

These are required to build against zimh and were not required for Open SIMH:

| Package | Why needed | Raspberry Pi OS (apt) | macOS (brew) |
|---|---|---|---|
| PCRE2 | `scp_pcre2.c` regex support (replaces optional PCRE1) | `libpcre2-dev` | `pcre2` |
| UUID API | `sim_uuid.c` host UUID generation | `uuid-dev` | (in SDK, no extra package) |

**Raspberry Pi OS install command (Bookworm/Trixie):**
```
sudo apt install libpcre2-dev uuid-dev
```

**macOS Homebrew:**
```
brew install pcre2
```
(UUID is provided by the Xcode SDK; no separate package needed.)

Detection and error messages are in `auto.def`; the configure step will
tell you exactly which package to install if either is missing.


## How to roll back to Open SIMH

If we ever need to return to Open SIMH:

1. In the Fossil repository, restore `src/SIMH/` from any commit before
   the zimh integration (the old flat layout: `src/SIMH/scp.c`,
   `src/SIMH/sim_*.c`, `src/SIMH/PDP8/`).
2. Restore `Makefile.in`, `auto.def`, `lib/simh.py.in`, `auto.def` from
   the same old commit.
3. The old tools `tools/simh-update.in` and `tools/simh-bisect.in` remain
   present in the repository and have never been modified; they are ready
   to use against `open-simh/simh` immediately.
4. Remove the new tool files (`tools/zimh-update.in`, `tools/zimh-bisect.in`,
   `tools/zimh-modernize-types`, `src/SIMH/core/zimh_version.h`).

The key advantage of our approach: *the old tools were never touched*, so
rollback is a pure restore from history rather than a reverse-engineering
exercise.


## How to update the zimh baseline (`tools/zimh-update`)

`tools/zimh-update` (generated from `tools/zimh-update.in`) is the
counterpart of the old `tools/simh-update` for the zimh era. Run it from
the build directory (same directory where you ran `./configure`):

```
make zimh-update
```

Or equivalently:

```
tools/zimh-update
```

The tool:
1. Checks for uncommitted changes in `src/SIMH/` and refuses to proceed
   (pass `-f` to force-revert and proceed anyway).
2. Clones `https://github.com/pmetzger/zimh.git` into
   `zimh-update-temp/simh/curr/` (or reuses an existing clone).
3. Creates a staging tree at `zimh-update-temp/simh/ours/` that mirrors
   our `src/SIMH/` layout, populated from the old baseline commit
   (`ZIMH_COMMIT` in `Makefile.in`).
4. Diffs the staging tree against our `src/SIMH/` to produce
   `zimh-update-temp/pidp8i.patch` — our local pidp8i additions.
5. Copies the new zimh tip-of-master files into `src/SIMH/` (layout
   mapping: zimh `src/core/` → our `src/SIMH/core/`, etc.).
6. Applies `pidp8i.patch` to get our additions back on top of the new
   baseline.
7. Regenerates `src/SIMH/core/zimh_version.h` from the new commit's
   `CMakeLists.txt`.
8. Updates `ZIMH_COMMIT` and `ZIMH_VERSION` in `Makefile.in`.
9. Rebuilds and runs the default boot script to test.

If the patch does not apply cleanly (because zimh changed the same lines
our patch touches), the tool stops before rebuilding and leaves the
working directory in a state where you can resolve the conflicts manually.
Use `tools/zimh-bisect` to narrow down which zimh commit introduced the
conflict.


## How to bisect a zimh regression (`tools/zimh-bisect`)

`tools/zimh-bisect` is the zimh-era counterpart of `tools/simh-bisect`.
It requires that `tools/zimh-update` has already been run at least once
(to set up the `zimh-update-temp/` working directory).

Usage follows `git bisect`:
```
tools/zimh-bisect start
tools/zimh-bisect bad <commit>    # known-bad commit
tools/zimh-bisect good <commit>   # known-good commit
# … zimh-bisect rebuilds and tests each candidate commit …
tools/zimh-bisect good            # or: tools/zimh-bisect bad
```

Each invocation: reverts `src/SIMH/`, checks out the bisect candidate from
`zimh-update-temp/simh/curr/`, applies `pidp8i.patch`, rebuilds
`bin/pidp8i-sim`, and leaves you at a shell prompt to test.


## zimh's required source list (what we compile)

This is what `Makefile.in`'s `SIM_OBJS` compiles (mapped to our paths):

**PDP-8 device files** (`src/SIMH/simulators/PDP8/` ↔ zimh `simulators/PDP8/`):
`pdp8_{clk,cpu,ct,df,dt,fpp,lp,mt,pt,rf,rk,rl,rx,sys,td,tsc,tt,ttx}.c`

**Simulator core** (`src/SIMH/core/` ↔ zimh `src/core/`):
`main.c`, `scp.c`, `scp_{breakpoint,cmdvars,context,expect,expr,
help_engine,parse,unit}.c`

**Shared library** (`src/SIMH/lib/` ↔ zimh `src/lib/`):
`dynstr.c`, `string_util.c`, `xalloc.c`

**Runtime** (`src/SIMH/runtime/` ↔ zimh `src/runtime/`):
`sim_{card,console,disk,disk_ramdisk,ether,fio,host_path,imd,rom_patch,
scsi,serial,sock,tape,tape_testlib,tempfile,time,timer,tmxr,uuid,video}.c`

**Not compiled** (files present in our tree but excluded from `SIM_OBJS`):
- `sim_ether_test.c` — only needed with `USE_NETWORK`; its companion
  function `eth_packet_matches_filter` in `sim_ether.c` is only defined
  in the `USE_NETWORK` code path.

**Not present in our tree** (zimh files we do not vendored):
- `sim_frontpanel.c`, `sim_BuildROMs.c`, `sim_slirp.c`, `pdp8_dpy.c`


## For developers using VSCode

VSCode's IntelliSense parses source files independently of the build
system. It does not read `Makefile.in`, so it does not know about the
`-I` paths in `SIM_CFLAGS`. Without those paths it cannot trace the
include chain `pdp8_defs.h` → `sim_defs.h` → `c_attrs.h`, causing it
to flag `FALLTHROUGH` (and potentially other symbols from `c_attrs.h`)
as undefined even though the build succeeds.

A template config is provided at `doc/vscode-c_cpp_properties.json`.
It lists the same include directories that `Makefile.in` passes to the
compiler.  To install it, copy it into the `.vscode/` directory at
your VSCode workspace root (the folder you opened in VSCode — typically
the parent of the Fossil sibling checkouts):

    mkdir -p /path/to/workspace/.vscode
    cp doc/vscode-c_cpp_properties.json /path/to/workspace/.vscode/c_cpp_properties.json

The template assumes the checkout is named `integrate-zimh/` under the
workspace root.  Adjust the `${workspaceFolder}/integrate-zimh/` prefix
in each path if your layout differs.  The file only needs updating if
the `src/SIMH/` directory structure changes — which should be rare.


## Open questions / future work

1. **`pdp8_dpy.c`**: zimh added this to `simulators/PDP8/` but does not
   include it in its own `add_simulator` source list. Worth investigating
   whether it overlaps with or complements pidp8i's GPIO front-panel work.
2. **`src/compat/`**: zimh provides compat shims for `strlcpy`, `strlcat`,
   `strndup`, etc. Both macOS (libSystem) and modern Debian glibc have
   these natively, so `src/SIMH/compat/` is currently empty. If a Debian
   Bookworm build fails with missing-symbol link errors, add the specific
   shim `.c` files and the `obj/SIMH/compat/` directory.
3. **zimh's frontpanel/display components** (`src/components/`): zimh has
   `src/components/frontpanel/` and `src/components/display/`. These might
   be relevant to pidp8i's GPIO work — worth a look when time permits.
4. **License clause**: zimh's README says "Do not contribute material taken
   from github.com/simh/simh unless you are the author." Purely a note for
   contributors; update `CONTRIBUTING.md` when this branch merges.


## Working directories for this effort

- Branch checkout: `/Users/wdc/src/pidp8i/integrate-zimh/` (sibling of
  `trunk/`, per project convention).
- zimh clone (full history): `integrate-zimh/simh-update-temp/simh/curr/`
  (Fossil-untracked; same spirit as `tools/simh-update`'s scratch clone).
- Reference for the pre-zimh (Open SIMH) local-patch state:
  `trunk/simh-update-temp-2025/pidp8i.patch` (2025-07-05 run; not on this
  branch).
