# Arch Linux + Wayland Optimizations

Bienvenido a mi repositorio personal de configuraciones y guías de optimización profunda para Arch Linux utilizando KDE Plasma en Wayland.

---

## Contenido del Repositorio

* `docs/optimizacion_arch.md`: La guía definitiva paso a paso sobre cómo exprimir el rendimiento del sistema, configurar gráficas híbridas, domar el consumo de RAM de las aplicaciones y alargar la vida útil de la batería.

---

## Entorno de Hardware y Software

| Componente | Detalle |
| --- | --- |
| **OS** | Arch Linux x86_64 |
| **Entorno de Escritorio** | KDE Plasma 6 (Wayland) |
| **Procesador** | AMD Ryzen 7 4800H (16 hilos) |
| **Gráficas** | AMD Radeon (Integrada) + NVIDIA GeForce GTX 1650 Ti Mobile (Dedicada - Optimus) |
| **Sistema de Archivos** | BTRFS |

---

## Herramientas Clave Implementadas

* Gestión de batería inteligente con `auto-cpufreq`.
* Ejecución de aplicaciones problemáticas (como Discord) de forma nativa bajo Wayland usando `vesktop`.
* Optimización de compilación multinúcleo en `makepkg` y `pacman`.

> Documentación creada para mantener el sistema volando y los recursos bajo estricto control.
