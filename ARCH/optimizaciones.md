# Guía de Optimización Definitiva: Arch Linux + KDE Plasma (Wayland)

> **Entorno:** KDE Plasma 6 (Wayland)
> **Hardware:** HP Pavilion Gaming Laptop (AMD Ryzen 7 4800H + NVIDIA GTX 1650 Ti Mobile)
> **Sistema de Archivos:** BTRFS

---

## 1. Gestión de Paquetes y Compilación (Rendimiento del Sistema)

Se configuró el sistema base para utilizar los 16 hilos del procesador Ryzen y realizar descargas en paralelo.

### Habilitar repositorios de 32 bits
Necesario para Steam y dependencias de juegos.
En `/etc/pacman.conf`, se descomentaron las siguientes líneas:
```ini
[multilib]
Include = /etc/pacman.d/mirrorlist
```

### Optimizar `pacman` (Descargas paralelas)
En `/etc/pacman.conf`, se habilitó la descarga simultánea:
```ini
ParallelDownloads = 5
```

### Optimizar `makepkg` (Compilación con todos los núcleos)
Para compilar paquetes desde el AUR a máxima velocidad, se editó `/etc/makepkg.conf`:
```ini
# Utilizar los 16 hilos del Ryzen 7 4800H
MAKEFLAGS="-j16"

# Forzar el uso de todos los hilos en la compresión
COMPRESSZST=(zstd -c -T0 --ultra -20 -)
```

---

## 2. Configuración de Gráfica Híbrida (Optimus: AMD + NVIDIA en Wayland)

Para evitar pantallas negras en Wayland y asegurar el correcto funcionamiento de ambas gráficas.

### Instalación de Controladores
Se optó por la versión DKMS para asegurar compatibilidad con actualizaciones del kernel:
```bash
sudo pacman -S linux-headers nvidia-dkms lib32-nvidia-utils nvidia-settings nvidia-prime lib32-mesa vulkan-radeon lib32-vulkan-radeon
```

### Early KMS (Kernel Mode Setting)
Se forzó la carga temprana de los módulos NVIDIA. En `/etc/mkinitcpio.conf`:
```ini
MODULES=(nvidia nvidia_modeset nvidia_uvm nvidia_drm)
```
Se regeneró la imagen del kernel con:
```bash
sudo mkinitcpio -P
```

### Activar DRM en GRUB
En `/etc/default/grub`, se añadieron los parámetros al final de la línea `GRUB_CMDLINE_LINUX_DEFAULT`:
```ini
GRUB_CMDLINE_LINUX_DEFAULT="loglevel=3 quiet nvidia_drm.modeset=1 nvidia_drm.fbdev=1"
```
Se actualizó el gestor de arranque:
```bash
sudo grub-mkconfig -o /boot/grub/grub.cfg
```

### Prevenir bugs de suspensión con NVIDIA
Se habilitaron los servicios para que la memoria de video se restaure correctamente al abrir la laptop:
```bash
sudo systemctl enable nvidia-suspend.service nvidia-hibernate.service nvidia-resume.service
```

---

## 3. Mantenimiento del Sistema de Archivos y Batería

### Limpieza de SSD (BTRFS)
Se habilitó el servicio de recorte en segundo plano para evitar degradación del disco:
```bash
sudo systemctl enable --now fstrim.timer
```

### Gestión Inteligente de CPU (auto-cpufreq)
Se reemplazó el gestor por defecto de KDE por uno que administra dinámicamente los gobernadores del procesador y el Turbo Boost.
```bash
# 1. Instalación desde AUR
paru -S auto-cpufreq

# 2. Desactivar el gestor conflictivo de KDE
sudo systemctl disable --now power-profiles-daemon

# 3. Habilitar auto-cpufreq
sudo systemctl enable --now auto-cpufreq

# 4. Instalar como demonio
sudo auto-cpufreq --install
```
*Comando de monitoreo:* `sudo auto-cpufreq --stats`

---

## 4. Corrección de Hardware: Trackpad

En laptops HP, el panel táctil (ELAN `i2c_hid`) a veces no despierta tras suspender el equipo. Se configuró un atajo nativo en Wayland para forzar su activación:

1. **Ruta:** Preferencias del Sistema > Teclado > Atajos.
2. **Acción:** `Activar/Desactivar panel táctil` (Touchpad Toggle).
3. **Mapeo:** Se asignó la combinación física `Fn + F1`.

---

## 5. Optimización de Aplicaciones

### Discord (Vesktop)
Se instaló `vesktop-bin` como alternativa nativa en Wayland para reducir drásticamente el consumo de RAM de Electron y permitir Screen Share con audio vía PipeWire.

**Ajustes aplicados en la App:**
- Aceleración por hardware: **Activada** (Utiliza la GPU integrada AMD).
- Compartir pantalla: **PipeWire**.

**Modo Wayland Nativo:**
Para forzar la ejecución fuera de XWayland y renderizar de forma nítida, se ejecuta con:
```bash
vesktop --enable-features=UseOzonePlatform --ozone-platform=wayland
```

### Navegador y Música Ligera
- **Spotify:** Se configuró el ecosistema `spotifyd` (servicio de fondo ligero en Rust) + `spotify-tui` (interfaz de terminal) para consumo mínimo de memoria.
- **LibreWolf:** Se limitaron los procesos de contenido IPC (`dom.ipc.processCount = 2`) y se activó la suspensión de pestañas sin uso para conservar la memoria RAM.
