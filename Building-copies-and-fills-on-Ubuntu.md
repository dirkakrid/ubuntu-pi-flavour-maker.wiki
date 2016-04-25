Building copies-and-fills on Ubuntu

Raspbian includes a package called copies-and-fills which provides optimized implementations of memset, memcpy, memcmp and memmove for ARM1176JZF-S and Cortex A7. These are provided by way of /etc/ld.so.preload

Currently building copies-and-fills in a PPA segfaults because I think the build system uses qemu. Are there compatible native build servers available?

  * http://archive.raspberrypi.org/debian/pool/main/r/raspi-copies-and-fills/
  * Homepage: https://github.com/bavison/arm-mem
  * Vcs-Git: https://github.com/RPi-Distro/arm-mem.git -b debian
  * Vcs-Browser: https://github.com/RPi-Distro/arm-mem/tree/debian