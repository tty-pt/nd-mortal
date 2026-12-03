## [1.0.5] - 2026-12-02

### Changed
- Updated README with full 9/9 platform install matrix and published updated software docs.

## [1.0.4] - 2026-12-02

### Added
- **Cross-Platform 9/9 Packaging (`Makefile`, `.github/workflows/ci.yml`)**:
  - Added Windows MinGW64 link flags (`-lstele`, `-Wl,--export-all-symbols`) and enabled Arch Linux (`pacman`), Windows (`winget` + Scoop), Android (`android-lib`), and iOS (`ios-lib` + SwiftPM XCFramework) packaging alongside `deb`, `apk`, `rpm`, `brew`, and `openbsd`.

### Changed
- **Portable `libstele/mk` Build Modernization (`Makefile`, `Doxyfile`, `.github/workflows/ci.yml`)**: Migrated to `include ttypt/include.mk` via Make search paths, dropped legacy `../mk` fallback, adopted `CFLAGS-LIB`/`CFLAGS-BIN` in `objects-set.mk`, updated `Doxyfile` `@INCLUDE` to `../libstele/mk/Doxyfile`, and added explicit `libstele` packaging dependencies in CI (`eb213d0`, `9973a6a`, `bb0816a`, `168292d`, `40d2e30`).
- Refactored stllog logging comments, removed add-prefix paths, and cleaned dependencies.

## [1.0.3]

- **Target Vitality Channel & UI Component (`<nd/mortal-bcp.h>`, `ux/mortal_ui.c`)**:
  - Added `nd_mortal_target_unpack()` for decoding BCP target entity vitality updates.
  - Added target health bar UI helper functions.
  - Adopted universal `BUD_DEFINE_STATE` and `BUD_SLOT_CONTRIBUTE` for mortal UI slot registration.
- **Two-Header Architecture (`<nd/mortal-types.h>`)**:
  - Extracted `<nd/mortal-types.h>` defining `mortal_t` and `enum huth`.
  - Removed `MORTAL_IMPL` preprocessor guards.
- **Documentation**:
  - Standardized README with man-src, art, and modder guide.

## [1.0.2]

- **The sibling `-I` lines are gone.** `CFLAGS += -I$(shell cd .. && pwd)/…`
  pointed at the axil-nd/nd sibling checkouts and only existed for a dev
  build: in CI those directories do not exist and every header comes from the
  installed packages named in `.github/workflows/ci.yml`. The build now
  resolves `<nd/…>` the way a packager sees it.
- **macOS: link with `-undefined dynamic_lookup`.** macOS `ld` rejects
  undefined symbols in a shared library, but `WARN` needs `stllog` — an
  engine-provided function pointer resolved at `dlopen` time (Linux allows
  this by default). `-undefined dynamic_lookup` is the Darwin equivalent, set
  as `LDFLAGS-libnd-mortal-Darwin` so no other platform is affected.

## [1.0.0]

- **nd-mortal is now an installable library rather than a build artifact of
  the engine.** It builds and installs exactly two files,
  `lib/libnd-mortal.so` and `include/nd/mortal.h`, following the same layout
  as `axil-tty` and `axil-auth`, and the same layout `nd-core` was converted
  to first. Previously `make` produced a `mortal.so` named by the engine's
  `mods.load` and installed nothing. There is no `lib/nd-mortal.so` symlink:
  `mods.load` names this module `libnd-mortal`, the installed filename, and
  `module_load_path()` only appends `.so`.

- **The link line is libxylem alone.** `LDLIBS := -lxylem`; the engine is not
  linked. `NEEDED` is `libxylem.so` and `libc.so.6`.

- **Death, healing and feeding are declared in `<nd/mortal.h>`.**
  `on_death`, `on_murder`, `on_birth`, `on_mortal_life`,
  `on_mortal_survival`, `mortal_damage`, `mcp_hp`, `heal`, `feed` are
  `XY_DECL`'d there; this TU defines `MORTAL_IMPL` because it `XY_IMPL`s the
  same names. `on_death` is both implemented and called here, so it goes
  through this module's own registered adapter via a small `_chain` helper —
  `XY_DECL` cannot coexist with `XY_IMPL` in one TU.

- **`call_verb`/`call_verb_to` never existed** and are gone from the port;
  death and damage messages go out as `nd_printf` + `nd_rwrite` via
  `OBJ.location`.

- **Dropped the `nd-mod.mk` dependency.** This module resolves the game's
  headers itself, the way every other house library does. `nd-mod.mk` has
  now been deleted.
