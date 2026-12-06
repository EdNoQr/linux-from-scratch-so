# Fase 2: Construcción de la Cadena de Herramientas Cruzada (Capítulo 5)

- **Binutils - Pass 1 (2.45):** Compilación e instalación del ensamblador y enlazador cruzados (`x86_64-lfs-linux-gnu-ld`) en `$LFS/tools`.
- **GCC - Pass 1 (15.2.0):** Compilación del compilador cruzado C/C++ junto con `mpfr`, `gmp` y `mpc` integrados, más generación completa de `limits.h`.
- **Linux API Headers:** Extracción y saneamiento de las cabeceras del kernel Linux hacia `$LFS/usr/include`.
- **Glibc (2.42):** Creación de enlaces simbólicos LSB, aplicación del parche FHS (`glibc-*-fhs-1.patch`), compilación de la biblioteca estándar de C y verificación del enlazador dinámico (`/lib64/ld-linux-x86-64.so.2`) mediante `readelf`.
- **Libstdc++:** Compilación e instalación de la biblioteca estándar de C++ (`libstdc++.so.6.0.34`) en `$LFS/usr/lib` y limpieza de archivos `.la`.
