# Shared library (zcommon): steps to do

The common code (`device`, `ds18b20_utils`, `httpreq`, `udp`, `utils`, `z_list`) was moved from
dzheat and dzthermostat into a new PlatformIO library, `zcommon`, next to the projects:

```
work/
  zcommon/        <- new git repo, nothing committed yet
  dzheat/
  dzthermostat/
```

Both projects reference it with `lib_deps = symlink://../zcommon` in `platformio.ini`, and both
build. Nothing has been tested on a device yet.

## 1. Test on the devices

Test before committing, so a problem can still be fixed in the same commits.

dzheat (heating controller):
- [ ] At startup every relay switches off, one after the other.
- [ ] The pumps and the gas furnace start at the earliest 60 s after startup, and the heartbeat's
      state hint shows `csapok váltása, N s` meanwhile.
- [ ] When heating starts from the gas furnace after the taps were in M2, the gas furnace starts
      only after the 60 s, and the buffer's top temperature does not rise anymore.
- [ ] The thermostat's heat on/off command is received reliably.
- [ ] The heartbeat carries `resetReason` and `uptime`.
- [ ] With `DEBUG` on (bench test), check the `monitor communication: N ms` lines in the serial log.

dzthermostat:
- [ ] Monitor communication (commands, heartbeat) and the relay switching work as before.
- [ ] With `DEBUG` on, only failed or slow (> 500 ms) requests are logged.

## 2. Measure the gas furnace's pump overrun

- [ ] Measure how long the gas furnace's pump keeps running after the furnace is switched off.
- [ ] Set `GF_OVERRUN_TIME` in `dzheat/src/heatctrl.cpp` (currently a 3 min placeholder), with
      some margin.

## 3. zcommon: first commit and GitHub

- [ ] Create the `zcommon` repository on GitHub (erdoshuba-eng/zcommon). Private is fine: the
      projects use the local folder, not the GitHub URL.
- [ ] Commit and push:
  ```
  cd work/zcommon
  git add -A
  git commit -m "common code: device, ds18b20_utils, httpreq, udp, utils, z_list"
  git branch -M main
  git remote add origin https://github.com/erdoshuba-eng/zcommon.git
  git push -u origin main
  ```

## 4. Commit the projects

Always commit and push `zcommon` first: a project commit that relies on a zcommon change does
not build on another PC until that change is pushed.

dzheat, check with `git status`. It also contains the earlier, not yet committed work
(http communication), so it may be worth splitting it into several commits:
- `platformio.ini`: `symlink://../zcommon`
- deleted: `src/device.cpp`, `src/ds18b20_utils.cpp`, `src/httpreq.cpp`, `src/udp.cpp`,
  `src/utils.cpp`, `src/z_list.cpp`, `include/device.h`, `include/ds18b20_utils.h`,
  `include/httpreq.h`, `include/udp.h`, `include/utils.h`, `include/z_list.h`
- `src/heatctrl.cpp`, `include/heatctrl.h`: waiting for the taps, non-blocking relay switching,
  `WF_MIN_TEMP`, `initOutputs()`
- `src/main.cpp`: reset reason and uptime in the heartbeat, timing log, `initOutputs()`
- `CLAUDE.md`: new

```
cd work/dzheat
git add -A
git commit
git push
```

dzthermostat, the same way:
- `platformio.ini`: `symlink://../zcommon`
- deleted: `src/device.cpp`, `src/ds18b20_utils.cpp`, `src/httpreq.cpp`, `src/udp.cpp`,
  `src/utils.cpp`, `include/device.h`, `include/ds18b20_utils.h`, `include/httpreq.h`,
  `include/udp.h`, `include/utils.h` (their uncommitted changes are merged into zcommon)
- `CLAUDE.md` (not tracked yet): already updated for zcommon
- `doksi/zcommon_steps.md`: this file

## 5. VS Code workspace

- [ ] Add zcommon to `work/arduino.code-workspace`, so it can be edited from the same window:
  ```json
  {
      "name": "zcommon",
      "path": "zcommon"
  }
  ```

## 6. Setting up another PC

Clone the repos side by side, in the same folder (its name does not matter):

```
git clone https://github.com/erdoshuba-eng/zcommon.git
git clone https://github.com/erdoshuba-eng/dzheat.git
git clone https://github.com/erdoshuba-eng/dzthermostat.git
```

`src/secr.cpp` is not in git: copy it to each project by hand. Then `pio run` in a project links
`../zcommon` automatically.

## 7. Daily work

- Before starting on a PC: `git pull` in zcommon too, not only in the project.
- A change in zcommon affects every project at its next build: build both projects (ESP32 and
  ESP8266) before committing it.
- Commit and push zcommon first, then the project.
- If a project ever has to stay on an older zcommon (e.g. a device rarely touched), switch that
  project to a tagged version: tag zcommon (`git tag v1.0.0 && git push --tags`) and use
  `lib_deps = https://github.com/erdoshuba-eng/zcommon.git#v1.0.0` in its `platformio.ini`.

## 8. Moving further files to zcommon

1. Compare the file in every project that has it (`diff`), and merge the differences.
2. Put the merged file into `zcommon/src/` (headers there too), and delete the project copies.
3. Project-specific settings stay in the project's `include/config.h`: the library is compiled
   with the project's `include` folder on its include path (`build.flags` in `library.json`).
   List the new requirements in `zcommon/README.md`.
4. New library dependencies go into `zcommon/library.json` (`dependencies`).
5. Build every project using zcommon.

Other projects in `work/` (meteor, szi, zdesk) may have their own copies of these files. They can
be moved to zcommon the same way; they will need `include/config.h` and whatever else the README
lists.

## 9. Backups

Before the move, the projects' own copies were saved to `/tmp/zcommon_backup/` (the httpreq ones
to `/tmp/httpreq_backup/`). `/tmp` is cleared at reboot: compare with them before that if needed.
Git also has every committed version.
