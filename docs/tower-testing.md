# Testing on this tower (personal, not for upstream)


`/srv/games-incoming/.tools/vodka.bat` was changed for testing (the original is saved as `vodka.bat.before-dev`):

- On every start it copies `.tools\Vodka-dev\vodka.exe` to `C:\Vodka\vodka.exe` if that file exists, and the stock
  `.tools\Vodka\vodka.exe` otherwise. Delete or rename `Vodka-dev` to go back to stock.
- It reads `NAME=value` lines from `.tools\vodka-tune.txt` (`#` comments a line out), so `LARP_*` settings can be
  tried with no rebuild and without editing the bottle.

The first line of `Vodka/play.log` says which build ran (`VODKA-BUILD-ID:cpuwine-<commit>` for this branch).
For unattended runs, `games-test` takes a `.test-request` and puts the log in `/srv/games-installed/tests/<id>/`.
Use keys only, because a `click=` killed the headless X server once. Reaching gameplay past the account screen is hit or miss,
so check that `fps-summary.py` finds gameplay intervals before comparing two runs.


## PGO collection in the bottle

The bottle's flatpak mounts `/srv/games-incoming` read-only (`bottles-lockdown`), so the game cannot
write `.drop`. Set `LLVM_PROFILE_FILE=C:\Vodka\vodka-pgo-%p.dmp` in `vodka-tune.txt`: `games-test`
copies new `*.dmp` files under 20 MB into `tests/<id>/` after each run. Then:

```sh
PGO_PROFRAW='/srv/games-installed/tests/vodka-pgo-gen-*/*vodka-pgo-*.dmp' bash linux/build-pgo.sh merge
```
