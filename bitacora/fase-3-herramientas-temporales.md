# Fase 3: Compilación Cruzada de Herramientas Temporales (Capítulo 6)

- **Utilidades base y shell (Cap. 6.2 – 6.4):** Compilación e instalación de `M4` (1.4.20), `Ncurses` (6.5-20250809, con compilación previa de `tic` en `$LFS/tools/bin` y enlace `libncurses.so -> libncursesw.so`) y `Bash` (5.3, creando el enlace `/bin/sh -> bash`).
- **Herramientas de sistema y archivos (Cap. 6.5 – 6.9):** Compilación de `Coreutils` (reubicando `chroot` a `/usr/sbin`), `Diffutils`, `File`, `Findutils` y `Gawk` (5.3.2).
- **Procesamiento de texto y compresión (Cap. 6.10 – 6.16):** Compilación de `Grep`, `Gzip`, `Make` (`--without-guile`), `Patch`, `Sed`, `Tar` y `Xz` (5.8.1, eliminando `liblzma.la`).
- **Binutils - Pass 2 (2.45, Cap. 6.17):** Recompilación nativa con `--enable-shared` para instalar `as` y `ld` en `$LFS/usr/bin` y limpieza de bibliotecas estáticas y `.la`.
- **GCC - Pass 2 (15.2.0, Cap. 6.18):** Recompilación nativa con soporte de hilos POSIX (`gthr-posix.h`) en `$LFS/usr/bin` y creación del enlace simbólico `/usr/bin/cc -> gcc`.
