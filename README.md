# F´ STM32H7 Project Tutorial

This repository contains both the [F´ Project Tutorial for STM32-SupportedMCUs](docs/fprime-tutorial-stm32-project.md) and the finished project it builds `Stm32h7Project/Deployments/Stm32h7Deployment`.
If you get stuck following the tutorial, this repository's own deployment is the "solution."
The tutorial walks through bootstrapping an F´ project, pulling in the
[`fprime-stm32`](https://github.com/fprime-community/fprime-stm32) and
[`fprime-baremetal`](https://github.com/fprime-community/fprime-baremetal)
libraries, generating and wiring a CubeMX project with the `fprime-stm32`
CLI, and building/flashing/testing a bare-metal deployment on real STM32H7
hardware (an STM32H753XIH6 on a STM32H753I-EVAL2 board, in the tutorial's
worked example) — with no RTOS and no dynamic memory allocation after boot.

## Prerequisites

1. Meet the [F´ System Requirements](https://github.com/nasa/fprime?tab=readme-ov-file#system-requirements).
2. Have [F´ installed](https://fprime.jpl.nasa.gov/latest/docs/getting-started/installing-fprime/).
3. Install the ARM GNU Toolchain (covered in the tutorial's step 2).
4. Have an F´-supported STM32 board and [STM32CubeMX](https://www.st.com/en/development-tools/stm32cubemx.html) installed — or skip the hardware sections if you don't have a board yet.

## Running the tutorial

Start at [`docs/fprime-tutorial-stm32-project.md`](docs/fprime-tutorial-stm32-project.md).
It walks through every step used to produce this repository's own
`Stm32h7Project/` from a fresh `fprime-bootstrap` project.

## Building this project

```shell
source fprime-venv/bin/activate
fprime-util generate stm32h7
fprime-util build stm32h7
```

`stm32h7` is a positional platform argument; `settings.ini` also sets it as
the `default_toolchain`, so the bare `fprime-util generate`/`build` forms
work too. See the tutorial's step 9 for host unit tests and step 11 for
running against `fprime-gds`/`fprime-yamcs`.

## Resources
- [Discussions](https://github.com/nasa/fprime/discussions)
- [Submit an Issue](https://github.com/nasa/fprime/issues)
- [F´ Community](https://github.com/fprime-community)
