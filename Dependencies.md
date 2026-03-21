# TLDR

glass requires:
Xorg (X11), libX11, libxcb, glibc, ncurses
(plus standard X11 auth libraries)

## Runtime

- libX11
  - Core X11 client library, this is used for handling windows, events, keybindings, etc.
- libxcb
- libXau
- libXdmcp
- libc
- libncurses

## Implicit
- linux-vdso
  - Kernel userspace helper
- ld-linux-x86-64
  - ELF loader

