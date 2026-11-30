# CYD Reference Architecture

A reusable, test-driven starting point for **ESP32-2432S028R "Cheap Yellow Display"** (CYD)
projects with an [LVGL](https://lvgl.io/) touchscreen UI.

The same app code runs in three places:

| Where | How | Why |
|---|---|---|
| **Desktop simulator** | SDL window; the mouse is your finger | Fast iteration without the board |
| **Headless unit tests** | Fake hardware with a hand-driven clock and touch | Test-driven development, no screen needed |
| **The CYD** | ILI9341 display + XPT2046 touch via LovyanGFX | The real thing |

The example app is deliberately tiny: a title and a "Tap me" button that counts taps. It
exercises every layer, from touch input through LVGL to the display, so you can confirm a
new board or toolchain works before writing any of your own code.

**Note:** keep this repository project-neutral. Start each new project from it; don't add
project-specific features here.

## Core ideas

- **App code never touches hardware.** Everything in `src/app/` talks to a three-function
  hardware interface, [`hal.h`](src/app/hal.h). Each build links exactly one implementation.
- **Thin entry points.** `main()` on the desktop and `setup()`/`loop()` on the CYD only call
  `app_setup()` and `app_loop()`.
- **Test first.** Write a failing Unity test, watch it fail, then make it pass. The fake HAL
  makes timing and touch testable without hardware.
- **No magic numbers.** Text lives in `strings.h`, pins and sizes in each platform's
  `platform_config.h`.
- **Built for a board without PSRAM:** partial draw buffers, fixed-size data, no heap churn.

The details, diagrams and rules are in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Layout

```
src/
  app/                 shared app code: app.*, ui.*, strings.h, hal.h (the interface)
  platform/
    sim/               desktop: main(), SDL HAL
    fake/              tests: fake HAL + test controls (hal_fake.h)
    cyd/               device: setup()/loop(), LovyanGFX HAL, pins in platform_config.h
test/
  test_ui/             the example screen
  test_app/            startup, HAL failure, loop timing, end-to-end tap
  test_hal_fake/       the fake keeps the hal.h contract
docs/
  ARCHITECTURE.md      how it fits together and how to extend it
  DEV_SETUP.md         Windows toolchain setup (PlatformIO, MSYS2/SDL2, CH340)
CLAUDE.md              instructions for Claude Code, including the architecture rules
```

## Getting started: a new project from this template

1. **Create a new, empty repository** on GitHub for the project.
2. **Clone this template** into a folder named after the new project, then point it at the
   new repository:
   ```powershell
   git clone https://github.com/foxms1010/cyd-reference-architecture.git my-cyd-project
   ```
   ```powershell
   cd my-cyd-project
   ```
   ```powershell
   git remote set-url origin https://github.com/<you>/my-cyd-project.git
   ```
   ```powershell
   git push -u origin main
   ```
3. **Make it yours:**
   - Rewrite this README and the "Goals and current focus" section of `CLAUDE.md`.
   - Change the example text in `src/app/strings.h`.
   - Replace the example screen (`src/app/ui.*` and `test/test_ui/`) with your own, test first.
4. **Set up the toolchain** with [docs/DEV_SETUP.md](docs/DEV_SETUP.md) (first time per
   computer).

## Everyday commands

| Task | Command |
|---|---|
| Run the simulator | `pio run -e native -t exec` |
| Run all tests | `pio test -e test` |
| Run one test suite | `pio test -e test -f test_app` |
| Build and upload to the CYD | `pio run -e cyd -t upload` |
| Serial monitor (exit with Ctrl+C) | `pio device monitor -e cyd` |

## Board quirks

- **Upside-down picture:** set `kRotation` to 1 or 3 in `src/platform/cyd/platform_config.h`.
- **Inverted colors** (some batches use an ST7789 panel): set `kPanelInvert = true`.
- **Taps land in the wrong place:** adjust the `kTouchRaw…` calibration values, or the touch
  `offset_rotation` in `hal_cyd.cpp`.
- **Upload hangs at `Connecting....`:** close the serial monitor, then hold BOOT.

## Versions

Pinned and known to work together: PlatformIO `espressif32@7.1.3` (Arduino core),
`lvgl/lvgl@9.2.2`, `lovyan03/LovyanGFX@1.3.0`. Unit tests use Unity on the `native`
platform.

## License

Apache License 2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE). This architecture was first
built for [Foxy Flight Wall](https://github.com/foxms1010/foxy-flight-wall).
