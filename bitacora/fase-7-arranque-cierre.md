# Fase 7: Arranque y Cierre (Capítulos 10 – 11)

- **Cap. 10.2:** Identificación de `/dev/sda2` por `UUID` y creación de `/etc/fstab`.
- **Cap. 10.3:** Compilación e instalación del Kernel Linux `6.16.1`, módulos y `/etc/modprobe.d/usb.conf`.
- **Cap. 10.4:** Creación de `/boot/grub/grub.cfg` y registro en GRUB (`40_custom` + `update-grub`).
- **Cap. 11.1 – 11.3:** Creación de `/etc/os-release` y `/etc/lsb-release`, salida de `chroot` y desmontaje.
- **Ajustes post-arranque:** Cambio de `root=UUID=...` a `root=/dev/sda2` en GRUB (arranque directo sin `initramfs`) y configuración de teclado `KEYMAP=us` en `/etc/vconsole.conf`.
