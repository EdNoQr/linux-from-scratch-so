# Fase 1: Paquetes Fuente y Entorno de Compilación (Capítulos 3 y 4)

- **Fuentes (`$LFS/sources`):** Descarga de paquetes y parches oficiales de LFS 13.1-systemd, resolución de espejo archivado para `ncurses-6.5-20250809.tgz`, validación al 100% mediante `md5sum -c md5sums` y asignación de propiedad a `root:root`.
- **Jerarquía base (`$LFS`):** Creación de `/etc`, `/var`, `/usr/{bin,lib,sbin}`, `/lib64`, `/tools` y enlaces simbólicos de unificación (`bin`, `lib`, `sbin` -> `usr/*`).
- **Usuario de construcción (`lfs`):** Creación del grupo y usuario `lfs` con propiedad exclusiva sobre los directorios de trabajo en `$LFS`.
- **Entorno aislado:** Configuración de `.bash_profile` (`exec env -i`) y `.bashrc` (`LC_ALL=POSIX`, `LFS_TGT=x86_64-lfs-linux-gnu`, `PATH=/mnt/lfs/tools/bin:/usr/bin`, `MAKEFLAGS=-j7`).
