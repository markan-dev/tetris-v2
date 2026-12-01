# Tetris V2

![showcase](examples/showcase.gif)

## Overview

**Tetris V2** is a `Tetris` game implemented in `C++`, featuring two distinct
`UI` implementations: one for a `console` environment and another for a
`HUB75 64x64 LED Matrix` display.

## Configuring

In the [config file](src/config/config.cpp) you can customize various parameters
of the game, such as `colors`, `controls`, and `UI` settings.

## Prerequisites

- [PlatformIO IDE](https://platformio.org/platformio-ide)
- [cmake](https://cmake.org/download/)
- [ncurses](https://ftp.gnu.org/gnu/ncurses/)
- [boost](https://www.boost.org/releases/latest/)

> **Note** Make sure to copy the `boost` headers into the [include](include) directory.

## Running

### LED Matrix

3. Open the `PlatformIO`.

4. Connect your `esp32` to your machine using a `USB` cable.

5. Build and upload the project:

```bash
pio run
```

### Console

1. Build project:

```bash
mkdir -p build
cd build
cmake ..
cmake --build .
cd ..
```

2. Run the game:

```bash
./build/src/tetris_v2
```

> **Warning** You may need to decrease the terminal `font size` to ensure a
> minimum display size of `64x64`.

## License

This project is licensed under the `MIT` License. See the [LICENSE](LICENSE)
file for details.
