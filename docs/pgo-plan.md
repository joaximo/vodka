# Plan: profile-guided optimisation (PGO) of `vodka.exe` on this tower

This plan is for an agent that picks the task up without this conversation. Read
`docs/linux-cpu-tuning.md` first. It covers how the bottle runs a dev build, the
tune file, the `games-test` harness, `linux/fps-summary.py`, and the measured
results so far.

## Goal and why PGO

The goal is higher gameplay FPS in GTA VI through VODKA under Wine on a Ryzen 5
7600X (6C/12T) with an RX 7900 XT. The game is CPU-bound:

- A system-wide `perf` profile shows all 12 hardware threads busy (idle about 1.5%).
- `vodka.exe` code takes about 31% of all CPU samples.
- The 4 list translators (`larp-list-*` threads) run at about 70% of a core each.

The layer's own time is spread over many branchy functions in `larp-gpu/src/draw.rs`:
`stage_lists`, `bind`, `promoted_table_view_slot`, `list_entry` and so on. No single
hotspot is left to hand-optimise. PGO lays out exactly this kind of code better
(branch layout, inlining, hot/cold splitting), typically by 5–15%. Every CPU
millisecond the layer saves goes to the title, because the machine is saturated.

**Success criterion:** at least 3% lower frame time at equal draw count, using the
`fit:` line of `linux/fps-summary.py --min-draws 3000`, across interleaved runs (see
step 6). No crash, and no new `ERROR`/`panicked` lines in `Vodka_play.log`.

## Environment (already set up; verify, don't reinstall)

| Thing | Where |
|---|---|
| Repo, branch `cpu-wine-tuning` (fork `joaximo/vodka`, upstream `skuza-oss/vodka`) | `~/IdeaProjects/vodka` |
| Rust 1.98.1 + `x86_64-pc-windows-msvc` target (includes `profiler_builtins`) | `~/.cargo`, `~/.rustup` |
| cargo-xwin, LLVM 23.1.7 (`clang-cl`, `lld-link`, `llvm-lib`, `llvm-ar`), DXC | links in `~/.local/bin`, files in `~/.local/opt` |
| Shell setup for every build | `export PATH=$HOME/.local/bin:$HOME/.cargo/bin:$PATH` |
| Normal build (2 min) | `VODKA_BUILD_ID=... bash linux/build.sh` → `target/x86_64-pc-windows-msvc/release/vodka.exe` (+ `vodka.pdb`) |
| Dev exe the bottle runs | `/srv/games-incoming/.tools/Vodka-dev/vodka.exe` (copied to `C:\Vodka\vodka.exe` on each start by `.tools/vodka.bat`) |
| Stock exe (fallback when `Vodka-dev` is missing) | `/srv/games-incoming/.tools/Vodka/vodka.exe` |
| Env vars for the game, any name | `/srv/games-incoming/.tools/vodka-tune.txt` (`NAME=value` per line, `#` comments) |
| Directory the bottle (user `gamer`) can write and you can read | `/srv/games-incoming/.drop` (`joaquim:gamer`, `rwxrwx---`), Windows path `Z:\srv\games-incoming\.drop` |
| Test runs | write `/srv/games-incoming/.test-request` (temp file, then `mv`); results in `/srv/games-installed/tests/<id>/` |

Constraints:

- The harness's `env=` only accepts `WINE*`/`DXVK*`/`VKD3D*`/... names. Put
  `LLVM_PROFILE_FILE` and `LARP_*` in `vodka-tune.txt` instead.
- `get=` only fetches small text files, so `.profraw` must come out through `.drop`.
- The harness ends a run by killing the game (TERM, then KILL). The LLVM profile
  runtime writes its file only on a clean exit, so **a dump hook is required** (step 1).
- Use keys only in requests. A `click=` killed the headless X server once.
- Do not run builds or `perf` during a measured run: they compete for the CPU.
- Gameplay starts about 240 s into a run, after the account screen. Reuse the request
  from `/srv/games-installed/tests/vodka-cpu-dev-b/request.txt` with a new `id=`. It
  runs 720 s and presses Return at 60–300 s.

## Step 1: timed profile dump hook (code change)

Add a cargo feature `pgo-dump` to `apps/larp/Cargo.toml` (`pgo-dump = []`). Under
`#[cfg(feature = "pgo-dump")]`, at start-up in `apps/larp/src/main.rs` (after logging
is set up), spawn one thread that:

1. Reads `LARP_PGO_RESET_AT_SECS` (default 240) and `LARP_PGO_DUMP_AT_SECS` (default 690).
2. Sleeps until the reset time, then calls `__llvm_profile_reset_counters()`. The
   profile then covers gameplay only, not shader compilation and menus.
3. Sleeps until the dump time, then calls `__llvm_profile_write_file()`, checks the
   return value (0 = ok), and logs at `info!` with the result. It writes once only:
   repeated writes into a merging (`%m`) file would count the same samples more than once.

Declarations, available only when built with `-Cprofile-generate`:

```rust
#[cfg(feature = "pgo-dump")]
unsafe extern "C" {
    fn __llvm_profile_reset_counters();
    fn __llvm_profile_write_file() -> i32;
}
```

Building the feature without `-Cprofile-generate` should fail to link. That's fine:
it is only ever built together with that flag. Commit this on the branch.

## Step 2: instrumented build

Use a separate target directory so the normal build stays intact:

```sh
cd ~/IdeaProjects/vodka && export PATH=$HOME/.local/bin:$HOME/.cargo/bin:$PATH
export CARGO_TARGET_DIR=$PWD/target-pgo-gen
export VODKA_BUILD_ID="pgo-gen-$(git rev-parse --short=12 HEAD)"
RUSTFLAGS="-C target-cpu=x86-64-v3 -Cprofile-generate=C:/Vodka/pgo-unused" \
  cargo xwin build --locked --release --target x86_64-pc-windows-msvc -p larp --features pgo-dump
```

`RUSTFLAGS` with `--target` does not reach build scripts, which is what we want. Only
Rust code is instrumented. The C/C++ parts (libdeflate, mimalloc, D3D12MA) are not,
and they are not where the time goes. The path in `-Cprofile-generate` is only a
default; `LLVM_PROFILE_FILE` (step 3) overrides it. If linking complains about
`profiler_builtins`, run `rustup component list --installed --toolchain 1.98.1` and
check the msvc target std. It contains `libprofiler_builtins-*.rlib` today.

Copy `target-pgo-gen/x86_64-pc-windows-msvc/release/vodka.exe` to
`/srv/games-incoming/.tools/Vodka-dev/vodka.exe`. Keep the previous dev exe as
`Vodka-dev/vodka.exe.prev` so it can be restored.

## Step 3: collect profiles

1. Check that the bottle can write `.drop` before spending a whole run. Add to `vodka-tune.txt`:
   ```
   LLVM_PROFILE_FILE=Z:\srv\games-incoming\.drop\vodka-%p.profraw
   LARP_PGO_RESET_AT_SECS=240
   LARP_PGO_DUMP_AT_SECS=690
   ```
   For the first check, use a short request (`seconds=120`) and
   `LARP_PGO_RESET_AT_SECS=30`, `LARP_PGO_DUMP_AT_SECS=90`. Then confirm a non-empty
   `.profraw` appears in `/srv/games-incoming/.drop/` and is readable by you. If it is
   not readable, the `gamer` umask is too strict: ask the user to run a copy step as
   `gamer` (like `.tools/share-larp.sh`). If no file appears, check `Vodka_play.log` for
   the hook's `info!` line and for the return value.
2. Do 2–3 full runs (720 s, the standard request) with the real reset/dump times.
   Each produces `vodka-<pid>.profraw`. The instrumented exe is slower, so fps will be
   lower in these runs. That is expected; the branch and call counts are what matter.
3. Remove the three lines from `vodka-tune.txt` afterwards. Commented out is fine.

The profile represents the save's current scene (the deck at the lake). That is fine
for the binding and translation code, which is the same everywhere. More varied
gameplay (driving) would only make it more general. If the user offers to play an
instrumented build themselves, take that.

## Step 4: merge

`llvm-profdata` must match rustc's LLVM, not the LLVM 23 in `~/.local/opt`:

```sh
rustup component add llvm-tools --toolchain 1.98.1
PD=~/.rustup/toolchains/1.98.1-x86_64-unknown-linux-gnu/lib/rustlib/x86_64-unknown-linux-gnu/bin/llvm-profdata
mkdir -p ~/IdeaProjects/vodka/pgo   # add pgo/ to .gitignore; profiles are machine and commit specific
$PD merge -o ~/IdeaProjects/vodka/pgo/vodka.profdata /srv/games-incoming/.drop/vodka-*.profraw
$PD show ~/IdeaProjects/vodka/pgo/vodka.profdata | head   # non-zero function count, max count sensible
```

## Step 5: optimised build

```sh
export CARGO_TARGET_DIR=$PWD/target-pgo-use
export VODKA_BUILD_ID="pgo-$(git rev-parse --short=12 HEAD)"
RUSTFLAGS="-C target-cpu=x86-64-v3 -Cprofile-use=$HOME/IdeaProjects/vodka/pgo/vodka.profdata -Cllvm-args=-pgo-warn-mismatch" \
  cargo xwin build --locked --release --target x86_64-pc-windows-msvc -p larp
```

Without `--features pgo-dump`. The profile must come from the same commit as the
source, or it will mismatch. A few mismatch warnings are tolerable; many mean the
profile is stale. Optionally make this a script, `linux/build-pgo.sh`, with `gen`,
`merge` and `use` subcommands that wrap steps 2, 4 and 5.

## Step 6: measure (noise is about ±2 fps per run)

Run interleaved A/B pairs, at least 3 of each, in the order A B A B A B:

- **A**: the current non-PGO branch build (`bash linux/build.sh`, same commit).
- **B**: the PGO build from step 5.

For each pair, swap the exe in `Vodka-dev/`, submit the standard request with a new
`id`, and wait for `status`. Make sure `vodka-tune.txt` has no active lines during
measurement. Then run:

```sh
python3 -I ~/IdeaProjects/vodka/linux/fps-summary.py --min-draws 3000 \
  /srv/games-installed/tests/<id>/Vodka_play.log ...
```

Compare the `fit:` predictions at 6k and 8k draws, plus median and p10 fps. A run with
no gameplay intervals (stuck at the account screen) is retried, not counted. Also
compare `preparing median` (submission-thread CPU work) and the `hitch:` lines.

Optional deeper check: with `kernel.perf_event_paranoid=-1` (the user must set it with
sudo), record `perf record -a -F 199 -- sleep 735` during one A and one B run. Compare
the `larp-list-*` threads' share and `vodka.exe` samples, using the method in
`docs/linux-cpu-tuning.md`. Map IPs in `[0x140000000, +SizeOfImage)` and resolve them
with `llvm-symbolizer --obj=<exe>`.

## Step 7: deliver

- If B wins by at least 3% on the fit, leave the PGO exe in `Vodka-dev/`. Commit the
  hook, `.gitignore` and the script. Do not commit `.profdata`. Add the results table to
  `docs/linux-cpu-tuning.md`. Push the branch.
- If not, restore `Vodka-dev/vodka.exe.prev`, and record the negative result in the
  doc so nobody repeats it blindly.
- Either way, tell the user which build is in the bottle (`VODKA-BUILD-ID` in the
  first log line), and remind them that **every code change requires redoing steps 2–5**.
- Leave `perf_event_paranoid` as you found it, and tell the user if it is still -1.

## Pitfalls

- A stale profile after any source change silently loses most of the benefit. Rebuild
  the profile.
- Do not combine with `-C target-cpu=znver4` or `[profile.local]` in the same experiment.
  Change one variable at a time. Try them as a later, separate A/B.
- Each run presses Return through the account screen and possibly dialogue, and the
  game autosaves, so the user's save may advance. Keep the number of runs reasonable,
  and mention it.
- The repo's `rust-toolchain.toml` pins 1.98.1. Don't use another toolchain's `llvm-profdata`.
