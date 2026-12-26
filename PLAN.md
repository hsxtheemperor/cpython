# CPython Raw Int64 Locals — Project Plan

**Pinned commit (origin/main):** `2c95041a3d5af7d0c3e6eb37523905a985ca41c3`

**Feature:** Optional static raw-value types (raw `int64` function locals) in CPython.

**Guidance:** Follows CPython's AI-tools policy (devguide.python.org/getting-started/ai-tools/): minimal, focused changes following existing style, with tests, backwards compatibility, and disclosure of AI assistance.

## Phases

| Phase | Status | Commit | Description |
|-------|--------|--------|-------------|
| 0 | Complete | — | Git repair, pull + pin, build dirs |
| 1 | Complete | — | Observe compiler; no semantic change |
| 2 | Complete | `a8d093535e` | Enforcement hack: `x: int = "hi"` raises `TypeError` |
| 3 | Complete | `0d442f9273` | CHECK_INT opcode for int-annotated locals |
| 4 | Complete | `f25b079663` | Raw int64 locals (CHECK_INT + new opcodes) |
| 4 (followup) | Complete | `19395db873` | Raw int64 local infrastructure |
| 5 | Complete | `a3ddd63714` | Strict runtime type checks (CHECK_FLOAT/STR/BOOL) |
| 6 | Complete | `ea52a55444` | Raw-or-promote semantics for raw int64 locals |
| 7 | Complete | `8c2a26f7f7`, `c31dc5c05a` | Finalize: whatsnew + bytecode changes docs |

**All 14 commits are on branch `phase-6-raw-or-promote`, pushed to origin.**

## New Opcodes

| Opcode | ID | Purpose |
|--------|-----|---------|
| `ADD_I64` | 1 | Raw int64 addition |
| `BOX_INT` | 4 | Box a tagged int to heap object |
| `UNBOX_INT` | 47 | Unbox a heap int to tagged int64 |
| `LOAD_FAST_RAW` | 93 | Load a raw (tagged) local |
| `STORE_FAST_RAW` | 118 | Store to a raw (tagged) local |
| `LOAD_CONST_RAW` | 85 | Load a raw int64 constant |
| `CHECK_INT` | 11 | Runtime type check for `int`-annotated locals |
| `CHECK_FLOAT` | 10 | Runtime type check for `float`-annotated locals |
| `CHECK_STR` | 12 | Runtime type check for `str`-annotated locals |
| `CHECK_BOOL` | 7 | Runtime type check for `bool`-annotated locals |

## Build Directories

- `build/` — Build artifact directory (debug build artifacts)
- Debug build (`--with-pydebug`) at repo root (`./python`)
- `build-release/` — Release build (`--enable-optimizations --with-lto`)

## Verification

- `test_compile`, `test_dis`, `test_grammar` pass on both debug and release builds (432 tests each)
- Manual smoke checks: raw arithmetic, type enforcement, int64 overflow boxed fallback, promotion of out-of-tagged-range values

## Left Uncommitted (Intentional)

- ~810 mode-only file permission changes (`100644 → 100755`) from the original repo repair — zero content changes, left uncommitted to avoid review noise, unrelated to the feature.

## Branch State

- Branch `phase-6-raw-or-promote` pushed to origin (`git@github.com:hsxtheemperor/cpython`), at HEAD `ca1014dca9`
- Working tree has zero pending content changes (~813 mode-only permission changes left uncommitted); ready for review.