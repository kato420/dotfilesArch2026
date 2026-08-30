---
tags:
  - ArchLinux
  - Kitty
  - Antigravity
  - TUI
  - Python
  - Dotfiles
tipo: Guía y Documentación Técnica
autor: Kato
fecha: 2026-08-29
---

# Gestor Visual de Sesiones para Antigravity CLI (`agy-sessions`) + Kitty Overlay

> [!abstract] Resumen Ejecutivo
> Implementación de una herramienta interactiva en terminal (**TUI**) con ventana modal flotante para gestionar, renombrar, eliminar y reanudar sesiones de **Antigravity CLI (`agy`)**. Se integra nativamente con la terminal **Kitty** mediante un atajo global de tipo overlay (`Ctrl + Shift + A`).

---

## 1. Motivación y Objetivos

Por defecto, **Antigravity CLI** identifica las conversaciones mediante identificadores UUID largos (ej. `9c74a8a2-e9f9-4781-9d0e-351689632983`). Aunque existe el comando `agy -c` para reanudar la última sesión, retomar sesiones anteriores o identificarlas a simple vista resultaba complejo.

### Objetivos Principales:
1. **Selector Visual:** Ventana interactiva con navegación por flechas (`↑` / `↓` o `j` / `k`) y búsqueda en tiempo real (`/`).
2. **Nombres Personalizados:** Capacidad de asignar un alias descriptivo a cada sesión en lugar de ver solo el mensaje inicial crudo.
3. **Persistencia:** Almacenamiento local de nombres en formato JSON (`session_names.json`).
4. **Eliminación Segura:** Opción para purgar completamente conversaciones antiguas y sus archivos de base de datos / logs.
5. **Integración con Kitty:** Apertura instantánea como ventana flotante (`overlay`) mediante combinación de teclas.

---

## 2. Arquitectura y Fuentes de Datos

La herramienta agrega y correlaciona información distribuida en varias rutas del entorno de Antigravity:

```mermaid
graph TD
    subgraph UI ["🖥️ Capa de Presentación"]
        Kitty["🐱 Kitty Terminal<br>(Atajo Ctrl+Shift+A)"]
        TUI["🎨 TUI Python (Curses)<br><code>~/.local/bin/agy-sessions</code>"]
        Kitty --> TUI
    end

    subgraph DataSources ["📂 Fuentes de Datos"]
        Hist["📜 <code>~/.gemini/.../history.jsonl</code><br>Prompts, workspaces y timestamps"]
        Brain["🧠 <code>~/.gemini/.../brain/&lt;id&gt;/</code><br>Logs de transcripción y contenido inicial"]
        DB["🗄️ <code>~/.gemini/.../conversations/*.db</code><br>Estados y bases de datos SQLite"]
        Names[("🏷️ <code>~/.gemini/.../session_names.json</code><br>Nombres personalizados")]
    end

    subgraph Action ["🚀 Ejecución"]
        AgyExec["⚡ <code>os.execvp('agy', ...)</code><br>Reanuda la conversación en la CLI"]
    end

    TUI <--> Hist
    TUI <--> Brain
    TUI <--> DB
    TUI <--> Names
    TUI -->|Enter| AgyExec
```

| Componente / Archivo | Ubicación | Propósito |
| :--- | :--- | :--- |
| **Script Ejecutable** | `~/.local/bin/agy-sessions` | Script principal en Python con interfaz `curses`. |
| **Historial de Prompts** | `~/.gemini/antigravity-cli/history.jsonl` | Extrae el primer mensaje de cada sesión y su fecha. |
| **Transcripts de Conversación** | `~/.gemini/antigravity-cli/brain/<cid>/` | Rescata el `USER_INPUT` original si no figura en el historial. |
| **Bases de Datos de Sesión** | `~/.gemini/antigravity-cli/conversations/<cid>.db` | Almacenamiento persistente del estado de la conversación. |
| **Registro de Nombres** | `~/.gemini/antigravity-cli/session_names.json` | Mapeo clave-valor `{ conversationId: "Nombre Personalizado" }`. |

---

## 3. Implementación del Código (`agy-sessions`)

El script se construyó íntegramente con la biblioteca estándar de Python sin requerir dependencias externas pesadas.

### A. Extracción Unificada de Sesiones
Se procesan en orden cronológico inverso todas las conversaciones detectadas:

```python
def get_all_sessions():
    custom_names = load_custom_names()
    sessions = {}
    
    # 1. Leer history.jsonl
    # 2. Explorar brain/<cid>/transcript.jsonl para prompts no indexados
    # 3. Escanear conversations/*.db para detectar sesiones archivadas
    ...
    # Asignar nombres personalizados o '[Sin nombre]'
    for s in sessions.values():
        s["name"] = custom_names.get(s["id"], "")
    
    return sorted(sessions.values(), key=lambda x: x["timestamp"], reverse=True)
```

### B. Borrado Atómico en 5 Capas
Para asegurar que una conversación eliminada no deje residuos ni reaparezca en el listado:

```python
def delete_session(cid):
    # 1. Remover alias en session_names.json
    save_custom_name(cid, "")
    # 2. Borrar base de datos *.db, *.db-wal, *.db-shm
    for p in glob.glob(os.path.join(CONV_DIR, f"{cid}*")):
        os.remove(p)
    # 3. Eliminar carpeta del árbol en brain/<cid>
    shutil.rmtree(os.path.join(BRAIN_DIR, cid), ignore_errors=True)
    # 4. Purgar líneas correspondientes en history.jsonl
    ...
    # 5. Limpiar registro en conversation_summaries.db
    ...
```

---

## 4. Inconvenientes Encontrados y Soluciones

Durante el desarrollo y pruebas en el entorno **Arch Linux + Kitty**, se presentaron varios desafíos técnicos:

### ⚠️ Inconveniente 1: Fallo al Renombrar (`curs_set() returned ERR`)
* **Problema:** Al presionar la tecla `r`, el cuadro de diálogo para renombrar se cerraba abruptamente sin guardar cambios.
* **Causa:** La llamada `curses.curs_set(1)` (que intenta hacer visible el cursor de la terminal) arrojaba una excepción `curses.error: curs_set() returned ERR` debido a que emuladores modernos de terminal como Kitty gestionan la visibilidad del cursor de forma distinta.
* **Solución:** 
  1. Envolver el control del cursor dentro de un bloque `try/except` seguro.
  2. Migrar la captura de entrada a `get_wch()`, permitiendo capturar cadenas Unicode directamente (incluyendo acentos, la letra `ñ`, `Backspace`, `Ctrl+U`, `Enter` y `Esc`) sin depender del cursor físico.

### ⚠️ Inconveniente 2: Desbordamiento de Celdas en Bordes de Curses
* **Problema:** En terminales con tamaños variables o al redimensionar la ventana, escribir caracteres multibyte en la última columna/fila generaba excepciones de renderizado.
* **Solución:** Se implementó una función auxiliar `safe_addstr(win, y, x, text, attr)` que calcula dinámicamente el ancho disponible (`avail = max_x - x`), truncando textos largos y protegiendo el margen inferior derecho.

---

## 5. Integración con Kitty Terminal

Para lanzar el selector en cualquier momento como una ventana flotante modal sobre la terminal activa:

En `~/.config/kitty/kitty.conf`:

```conf
# Lanzar el gestor de sesiones de Antigravity como ventana flotante overlay
map ctrl+shift+a launch --type=overlay /home/cs/.local/bin/agy-sessions
```

> [!TIP]
> Al usar `--type=overlay`, la ventana de Kitty se superpone a la sesión actual sin crear pestañas adicionales ni desordenar el espacio de trabajo. Al salir con `Esc` o `Enter`, la ventana overlay se cierra y te devuelve exactamente a tu flujo de trabajo o inicia `agy`.

---

## 6. Guía Rápida de Atajos de Teclado

| Tecla | Función |
| :---: | :--- |
| **`↑` / `↓`** o **`k` / `j`** | Navegar entre las conversaciones. |
| **`Enter`** | Reanudar la conversación seleccionada (`agy --conversation <id>`). |
| **`r`** o **`F2`** | Abrir modal para **renombrar** la sesión. |
| **`d`** o **`x`** o **`Supr`** | Abrir confirmación para **eliminar** la sesión permanentemente. |
| **`/`** | Activar la barra de **búsqueda / filtro** en tiempo real. |
| **`c`** | Continuar la **última conversación** activa (`agy -c`). |
| **`n`** | Iniciar una **nueva sesión** limpia (`agy`). |
| **`q`** o **`Esc`** | Cerrar el gestor. |

---

## 7. Resultado Final

El resultado es una herramienta nativa, rápida y ligera que transforma la experiencia de uso de Antigravity CLI, convirtiendo hashes crudos en un historial ordenado y legible con atajos de teclado fluidos.
