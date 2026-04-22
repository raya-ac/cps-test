# cps-test

A native CPS (clicks per second) tester that accurately handles 1000+ CPS.

## Current implementation

`cps-test.c` — GTK3/C, Linux only. Uses `clock_gettime(CLOCK_MONOTONIC)` for precision and `GDK_BUTTON_PRESS_MASK` with minimal click-handler overhead so the measurement doesn't interfere with the counting.

### Build

```sh
gcc cps-test.c -o cps-test $(pkg-config --cflags --libs gtk+-3.0) && ./cps-test
```

## Planned: Zig + Capy rewrite

The goal is a cross-platform rewrite in [Zig](https://ziglang.org/) using [Capy](https://github.com/capy-ui/capy) for native GUI on Linux and Windows (macOS planned). Cross-compile to all targets from a single machine with `zig build`.
