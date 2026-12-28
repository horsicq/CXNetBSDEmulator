# CXNetBSDEmulator

Run NetBSD programs (ELF) for i386 and amd64 on another system, with modeled user-space services: threads, signals, time, files, sockets and kqueue. Static programs run by themselves. Dynamically linked programs use the loader and the libraries of a real NetBSD system, which you supply.

## Run

```sh
CXNetBSDEmulator program
CXNetBSDEmulator --root DIR program arguments
```

`DIR` is a folder with the unpacked NetBSD system files (`libexec`, `lib`, `usr`). They are in the set `base.tar.xz` of a NetBSD release; the i386 libraries for a 64-bit system are in `base32.tar.xz`. The files are not part of this project.

Use `CXNetBSDEmulatorTUI` for the terminal interface or `CXNetBSDEmulatorGUI` for the desktop interface. Use `--workdir` to set the host directory available to guest file operations. The program sees it as `/workdir`. A program can start others, for example a shell with pipelines: `--root DIR DIR/bin/sh`.

Job control works in such a shell: Ctrl+Z stops the program in front, `jobs` lists the stopped ones, `fg` and `bg` let them go on, and Ctrl+C ends the program in front, not the emulator. Close the window or type `exit` to leave the shell; in the terminal interface, Ctrl+] closes the emulator.

## Limits

- At most 64 processes run at once. The machine state cannot be saved while there is more than one.
- Sockets connect only the processes of one emulator run; `socketpair` is not there.
- Only x86 and x86-64 programs run.
- `long double` arithmetic has the precision of `double`.

## Build and package

Initialize the pinned dependencies under `dep/`. The Linux GUI requires GTK 3 development headers.

```sh
git submodule update --init --recursive
cmake -S . -B build -DBUILD_TESTING=OFF
cmake --build build --config Release
```

The maintained layout also works with a sibling `_mylibs/` directory and CXEmulator beside this checkout.

Run `bash packaging/linux.sh` on Linux or `packaging\windows.cmd` on Windows. The archive is written to `release/`.
