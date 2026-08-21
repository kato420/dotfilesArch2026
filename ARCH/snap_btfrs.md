# Sistema de Snapshots BTRFS + GRUB: Optimización "Zero-Daemon"

Este documento detalla la implementación de un sistema de copias de seguridad automáticas (snapshots) integrado en el menú de arranque de GRUB para Arch Linux. A diferencia de las configuraciones tradicionales, esta versión está diseñada con una arquitectura de **cero procesos en segundo plano**, priorizando el ahorro de memoria RAM y minimizando la escritura innecesaria en el SSD.

---

## Características del Sistema

La configuración está diseñada a medida para el siguiente entorno:

*   **Sistema Operativo:** Arch Linux x86_64
*   **Procesador:** AMD Ryzen 7 4800H (16 hilos)
*   **Memoria RAM:** 8 GB (Limitante crítica para procesos en segundo plano)
*   **Sistema de Archivos:** BTRFS
*   **Estructura de Subvolúmenes (Aislamiento de Datos):**
    *   `@` (Raíz `/`): Contiene el sistema operativo. **Es el único subvolumen al que se le aplican snapshots.**
    *   `@home` (`/home`): Datos y configuraciones del usuario. Aislado de los snapshots para evitar pérdida de archivos personales al restaurar el sistema.
    *   `@log` (`/var/log`): Registros del sistema aislados para poder auditar errores incluso después de restaurar una copia anterior.
    *   `@pkg` (`/var/cache/pacman/pkg`): Caché de paquetes aislada para no tener que volver a descargar actualizaciones tras un rollback.

---

## El Problema: Consumo Excesivo de Recursos

**La configuración tradicional (La que se descartó):**
Normalmente, la integración de Snapper con GRUB recomienda instalar `inotify-tools` y habilitar el servicio `grub-btrfsd.service`. Este demonio se ejecuta permanentemente en segundo plano vigilando el directorio `/.snapshots`. Adicionalmente, se suelen habilitar temporizadores (`snapper-timeline.timer`) que toman fotos del sistema cada hora.

**El impacto negativo:**
1.  **Fugas de Memoria (Memory Leaks):** Al monitorear constantemente los cambios en un sistema BTRFS activo, `grub-btrfsd` tiende a acumular procesos y termina devorando entre 1.5 GB y 2 GB de RAM. En un equipo con 8 GB de memoria total, esto representa una pérdida inaceptable del ~25% de los recursos del sistema.
2.  **Desgaste del SSD:** Tomar fotos del sistema cada hora o cada día genera un volumen masivo de operaciones de escritura/lectura y fragmentación de metadatos en BTRFS, degradando la vida útil del disco a largo plazo sin un beneficio real.

---

## La Solución: Arquitectura Basada en Hooks (Zero-Daemon)

Para solucionar el consumo de recursos, se eliminó por completo el monitoreo en segundo plano. El sistema ahora funciona de manera reactiva, activándose **exclusivamente** durante las transacciones de instalación, actualización o eliminación de paquetes.

### 1. Desactivación de Temporizadores y Demonios
*   Se limitaron todos los intervalos de tiempo en `/etc/snapper/configs/root` a `0` (`TIMELINE_LIMIT_HOURLY="0"`, etc.).
*   Se descartó el servicio `grub-btrfsd`.
*   Solo se mantiene activo `snapper-cleanup.timer`, el cual se ejecuta una vez al día de forma efímera para purgar fotos antiguas y mantener el SSD limpio.

### 2. Snapshots Inteligentes (`snap-pac`)
Se delegó la captura de imágenes a `snap-pac`. Esta herramienta funciona como un *hook* (gancho) nativo de `pacman`. Cuando se ejecuta un comando (ej. `paru -S cmatrix`), `snap-pac` toma una foto (PRE), se instala el paquete, y luego toma otra foto (POST). Una vez terminado, el proceso muere y libera el 100% de la RAM.

### 3. Actualización Automatizada de GRUB (El "Hook Mágico")
Al no tener un demonio vigilando las fotos nuevas, GRUB no se enteraría de que existen. Para solucionarlo, se creó un gancho personalizado en pacman:

**Archivo:** `/etc/pacman.d/hooks/zzz-grub-btrfs.hook`
```ini
[Trigger]
Operation = Install
Operation = Upgrade
Operation = Remove
Type = Package
Target = *

[Action]
Description = Actualizando menú de GRUB con nuevos snapshots de BTRFS...
Depends = grub
When = PostTransaction
Exec = /usr/bin/grub-mkconfig -o /boot/grub/grub.cfg
```

**Justificación del nombre (`zzz-grub-btrfs.hook`):**
Pacman ejecuta los ganchos de post-transacción en estricto orden alfabético. El gancho oficial de `snap-pac` responsable de tomar la foto POST se llama `zz-snap-pac-post.hook`. Al nombrar nuestro archivo con `zzz`, forzamos al sistema a generar el archivo de configuración de GRUB en el **último lugar absoluto**, asegurando que la foto POST sea capturada e inyectada exitosamente en el menú de arranque.

---

## Resultado Final

*   **RAM consumida en segundo plano:** 0 MB.
*   **Procesos huérfanos:** 0.
*   **Protección:** Total. Cada instalación crítica tiene su punto de restauración previo y posterior, disponible instantáneamente desde el menú de arranque del sistema.
