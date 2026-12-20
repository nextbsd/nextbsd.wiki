For people working on the installer. To install NextBSD, see the [documentation](https://www.nextbsd.org/documentation/).

If you want to see the UI without touching hardware, it runs on any host:

```sh
cmake -S src/nextbsd-installer -B build -G Ninja
cmake --build build -j
./build/nextbsd-installer --demo
```

`--demo` presents synthetic disks and simulates the install, and is implied
automatically on any non-FreeBSD host. `--dry-run` makes the engine print each
command instead of running it. Source lives in
[`nextbsd-userland/src/nextbsd-installer`](https://github.com/nextbsd/nextbsd-userland/tree/main/src/nextbsd-installer).
