# Architecture

How the code is organized, why, and how to extend it. The short version: **app code never
touches hardware.** It talks to a small hardware interface (`hal.h`), and each build links one
implementation of that interface: an SDL window on the desktop, an in-memory fake for tests, or
the real display and touch controller on the CYD.

## Layers

```mermaid
flowchart TD
    subgraph Entry["Platform entry point (one per platform)"]
        SimMain["sim/main.cpp<br/>main()"]
        CydMain["cyd/main.cpp<br/>setup() / loop()"]
        TestMain["test/test_*/test_main.cpp<br/>Unity main()"]
    end
    subgraph App["src/app/ (shared by every build)"]
        AppC["app.cpp<br/>app_setup() / app_loop()"]
        UI["ui.cpp and other modules<br/>LVGL widgets, pure logic"]
        HalH["hal.h<br/>hardware interface"]
    end
    subgraph HAL["HAL implementations (exactly one per build)"]
        Sim["platform/sim<br/>SDL + std::chrono"]
        Fake["platform/fake<br/>hand-driven clock, in-memory display"]
        Cyd["platform/cyd<br/>LovyanGFX + Arduino"]
    end
    SimMain --> AppC
    CydMain --> AppC
    TestMain --> AppC
    TestMain --> UI
    AppC --> UI
    AppC --> HalH
    HalH -.implemented by.-> Sim
    HalH -.implemented by.-> Fake
    HalH -.implemented by.-> Cyd
```

| Layer | Files | May include | Job |
|---|---|---|---|
| Entry point | `src/platform/<p>/main.cpp` | `app/app.h`, the platform's own headers | Start the app and run its loop. Decide what to do if startup fails. Nothing else. |
| App | `src/app/` | LVGL, `hal.h`, other `src/app/` headers, portable header-only libraries, standard C++ | Everything the user sees and every decision the program makes. |
| HAL interface | `src/app/hal.h` | `<cstdint>` | The contract: what the app needs from any hardware. |
| HAL implementation | `src/platform/<p>/hal_<p>.cpp` | Anything that platform needs (SDL, Arduino, LovyanGFX…) | Keep the contract on that platform. |

### Which build links what

`build_src_filter` in `platformio.ini` picks one platform folder per environment:

| Env | Command | Sources | Used for |
|---|---|---|---|
| `native` | `pio run -e native -t exec` | `app/` + `platform/sim/` | Desktop simulator; the mouse is the finger |
| `test` | `pio test -e test` | `app/` + `platform/fake/` + one `test/test_*/` | Headless unit tests |
| `cyd` | `pio run -e cyd -t upload` | `app/` + `platform/cyd/` | The real board |

Each platform's `platform_config.h` defines the same `platform_cfg::kDisplayWidth/Height`, so
code and tests agree on the screen size, plus whatever pins and speeds that platform needs.

## The HAL contract (`hal.h`)

Three free functions. Every implementation must behave exactly as their docstrings say; the
`test_hal_fake` suite pins this down for the fake.

| Function | Contract |
|---|---|
| `uint32_t hal_get_tick_ms()` | Monotonic milliseconds from an arbitrary start; wraps at 2³² like Arduino's `millis()`. The app registers it with `lv_tick_set_cb()`. |
| `void hal_sleep_ms(uint32_t ms)` | Blocks for **at least** `ms`. On the ESP32 it must yield to other tasks (Wi-Fi). |
| `bool hal_init_display_and_input()` | Pre: `lv_init()` was called. On true: a default LVGL display of `kDisplayWidth × kDisplayHeight` exists with a pointer input attached. On false: **nothing** was created (all-or-nothing), and the caller must not build widgets or run the loop. The HAL only reports failure; the entry point decides (sim exits with 1, device prints to serial and halts). |

**Who calls LVGL:** the app owns `lv_init()`, `lv_tick_set_cb()` and `lv_timer_handler()`. The
HAL only creates and registers the display and input devices.

**Startup order** (in `app_setup()`): `lv_init()` → register the HAL tick → HAL init (stop if it
fails) → build the UI. The display must exist before anything draws on it.

## Rules that keep it working

1. **`src/app/` never includes SDL, Arduino or LovyanGFX.** Tests build `src/app/` without
   them, so a stray include fails the test build immediately, which is the point.
2. **Entry points stay thin:** `app_setup()` and `app_loop()` only.
3. **No hard-coded literals:** text in `strings.h`, hardware values in `platform_config.h`,
   app settings in a `constexpr` namespace (`app_cfg::…`). Names are `kPascalCase`.
4. **UI builders return handles** (`UiHandles ui_create()`) instead of storing widgets in
   globals, so tests can reach every widget and rebuilding resets state.
5. **Time is a parameter in pure logic.** Modules that depend on time take `now_ms` as an
   argument instead of reading a clock, so tests can step to the exact millisecond.
6. **Services are interfaces** (network, storage): defined in `src/app/`, one implementation
   per platform, with saved JSON fixtures for the simulator and tests.
7. **Memory on the device:** no PSRAM. Use fixed-size `char` arrays and caller-provided arrays
   for data that's rebuilt often, partial LVGL draw buffers, and filtered JSON parsing.

## Testing

- **Test-driven:** write the test first, run it and watch it fail on its assertions (give new
  functions a stub that compiles), then implement until it passes.
- **One Unity suite per module** in `test/test_<module>/test_main.cpp`, each with its own
  `main()`. Each test gets a fresh LVGL instance in `setUp()`/`tearDown()`.
- **The fake HAL** (`hal_fake.h`) lets tests set the clock, make init fail, move the pointer,
  and read how long the app slept. `hal_sleep_ms()` advances the fake clock instead of waiting,
  so timing tests run instantly.
- **End-to-end taps:** set the fake pointer down, run `app_loop()` a few times so LVGL's input
  timer sees it, lift it, run the loop again. See `test_loop_turns_pointer_press_into_tap`.
- **Watch for false greens:** a test that passes against a stub (for example "returns false
  on failure" when the stub always returns false) only becomes meaningful once the real code
  exists.

## Extending it

### Adding an app feature

1. Write `test/test_<feature>/test_main.cpp` against a new header in `src/app/`.
2. Add a stub `.cpp` so it compiles; run `pio test -e test -f test_<feature>` and see red.
3. Implement until green; then wire it into `app.cpp` (and update `test_app` first if the
   startup or loop behavior changes).

### Adding a platform (for example a bigger capacitive display)

1. Create `src/platform/<name>/` with `platform_config.h` (same `platform_cfg` names for the
   display size), `hal_<name>.cpp` (the three HAL functions, all-or-nothing init) and an entry
   point that only calls `app_setup()`/`app_loop()`.
2. Add `[env:<name>]` with `extends = base` and
   `build_src_filter = +<app/> +<platform/<name>/>`.
3. `src/app/` should need no changes. If it does, something hardware-specific leaked into it.

### Adding a service (network, storage)

1. Define an interface in `src/app/` (an abstract class or a set of free functions).
2. Implement it per platform: live (Wi-Fi/HTTPS) on the device, fixture-backed for the
   simulator and tests. Save real responses under `test/fixtures/`.
3. Keep parsing separate from fetching, so the parser can be tested against fixtures.
   Keys and the user's location go in `secrets.h`, never in committed files.

## CYD notes

- **LovyanGFX device class** (`hal_cyd.cpp`): bus (HSPI) → panel (ILI9341, native 240×320
  portrait) → backlight (PWM on 21) → touch (XPT2046 on VSPI, not shared). Constructing it only
  stores settings; `init()` touches hardware.
- **Orientation:** `kRotation` 1 or 3 (landscape either way round). Touch follows the rotation;
  if taps are mirrored, set the touch `offset_rotation`. White shows black → `kPanelInvert`.
- **Flush:** LVGL renders `kDrawBufLines` rows into a static buffer; the flush callback pushes
  them with `writePixels((lgfx::rgb565_t*)…)` and must end with `lv_display_flush_ready()`.
- **No `main()`:** the Arduino core owns it and calls `setup()` once, then `loop()` forever.
- **Uploading:** close the serial monitor first (it holds the port). If it hangs at
  `Connecting....`, hold BOOT.
