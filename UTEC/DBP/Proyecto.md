---
tags:
  - DBP
  - CS2031
  - ProyectoFinal
  - SpringBoot
  - React
  - ReactNative
curso: Desarrollo Basado en Plataformas (CS2031)
autor: Kato
tipo: Propuesta de Proyecto Final
---

# Propuesta de Proyecto Final: Sistema de Gestión de Solicitudes Multimedia

> [!abstract] Resumen del Proyecto
> **Curso:** Desarrollo Basado en Plataformas (CS2031)  
> 
> El presente documento detalla la propuesta técnica para el desarrollo de un **"Sistema de Gestión de Solicitudes Multimedia"**. Este proyecto consiste en la creación de una plataforma web y móvil que actúa como un **intermediario inteligente (orquestador)** entre usuarios finales y un ecosistema de servidores de automatización de descargas (*Radarr, Prowlarr, qBittorrent, Bazarr*).
> 
> La aplicación permitirá a los usuarios buscar contenido, seleccionar la calidad deseada y enviar la solicitud de descarga de manera intuitiva, delegando el trabajo logístico al servidor backend.

---

## 1. Presentación del Proyecto

El presente documento detalla la propuesta técnica para el desarrollo de un **"Sistema de Gestión de Solicitudes Multimedia"**. Este proyecto consiste en la creación de una plataforma web y móvil que actúa como un intermediario inteligente (orquestador) entre usuarios finales y un ecosistema de servidores de automatización de descargas (**Radarr, Prowlarr, qBittorrent, Bazarr**). 

La aplicación permitirá a los usuarios buscar contenido, seleccionar la calidad deseada y enviar la solicitud de descarga de manera intuitiva, delegando el trabajo logístico al servidor backend.

---

## 2. Objetivos

### Objetivo General

> [!info] Objetivo General
> Desarrollar una plataforma integral (**Backend, Web y Móvil**) para la gestión automatizada de peticiones de medios, garantizando **seguridad**, **asincronía** y **control de calidad** en la descarga de archivos.

### Objetivos Específicos

- [x] **Diseñar una API RESTful robusta:** Que consuma servicios externos y exponga endpoints seguros para los clientes.
- [x] **Implementar control de acceso y roles:** Para diferenciar entre administradores y usuarios invitados.
- [x] **Procesar información compleja:** Proveniente de APIs de terceros utilizando Objetos de Transferencia de Datos (**DTOs**).
- [x] **Desarrollar interfaces de usuario responsivas:** Para entornos web y aplicaciones móviles nativas.

---

## 3. Justificación y Propósito

> [!quote] Problemática Actual
> Actualmente, la gestión de un servidor multimedia doméstico requiere **conocimientos técnicos**. Cuando amigos o familiares desean agregar contenido, suelen recurrir a mensajes informales, lo que genera desorden y dificulta el control de calidad (resolución, idioma, subtítulos).

### Solución Planteada

Este proyecto resuelve dicho problema centralizando las peticiones en un **portal amigable**:

1. **Automatización de búsqueda:** El sistema busca automáticamente el contenido solicitado en indexadores configurados.
2. **Filtro de calidad:** Filtra las opciones de calidad (ej. `1080p`, `4K`).
3. **Notificación de estado:** Informa en todo momento el avance y estado de la descarga.
4. **Disponibilidad en Streaming:** Culmina con la disponibilidad del medio en plataformas de streaming como **Jellyfin** o **Plex**.

---

## 4. Tecnologías y Arquitectura

```mermaid
graph TD
    subgraph Frontend ["📱 Capa Frontend / Clientes"]
        Web["🌐 Web Portal<br><b>React + Tailwind CSS</b><br>Catálogo, búsqueda y solicitudes"]
        Mobile["📱 Mobile App<br><b>React Native + Expo</b><br>Aprobación y monitoreo"]
    end

    subgraph Backend ["⚙️ Capa Backend / Orquestación"]
        Server["🚀 Servidor Principal<br><b>Java + Spring Boot</b><br>Spring Security (JWT) / Events"]
        DB[("🗄️ Base de Datos<br><b>PostgreSQL</b><br>JPA / Hibernate")]
        Server <--> DB
    end

    subgraph Automation ["⚡ Integraciones / Ecosistema Local"]
        Prowlarr["🔍 Prowlarr<br><i>Rastreo e Indexadores</i>"]
        Radarr["🎬 Radarr<br><i>Gestión de Películas</i>"]
        qBit["📥 qBittorrent<br><i>Descarga Automatizada</i>"]
        Bazarr["💬 Bazarr<br><i>Gestión de Subtítulos</i>"]
        MediaServer["🍿 Jellyfin / Plex<br><i>Servidor Multimedia</i>"]
    end

    Web -->|REST API| Server
    Mobile -->|REST API| Server
    Server --> Radarr
    Server --> Prowlarr
    Radarr --> qBit
    Server -.->|Evento Post-Descarga| Bazarr
    qBit --> MediaServer
    Bazarr --> MediaServer
```

### Tabla de Tecnologías y Componentes

| Capa | Tecnologías Seleccionadas | Propósito en el Sistema |
| :--- | :--- | :--- |
| **Backend** | `Java`, `Spring Boot`, `PostgreSQL` | Orquestación de APIs, manejo de base de datos, lógica de negocio y seguridad. |
| **Frontend Web** | `React`, `Tailwind CSS`, `HTML` | Portal de usuarios para catálogo, búsqueda y envío de solicitudes. |
| **Mobile** | `React Native`, `Expo` | App de administración para aprobar solicitudes y revisar el estado en cualquier lugar. |
| **Integraciones** | `Radarr`, `Prowlarr`, `qBittorrent` | Servicios locales de rastreo y descarga automatizada. |

---

## 5. Alineación con el Sílabo del Curso

El proyecto está diseñado estructuralmente para aplicar todos los conceptos enseñados en el desarrollo de la materia:

### Backend y Persistencia

> [!note] REST APIs, ORM y Manejo de Datos
> - **Consumo y Creación de REST APIs:** El núcleo del proyecto interactúa bidireccionalmente con las APIs de *Radarr/Prowlarr* y expone las propias para el portal en *React*.
> - **Mapeo Objeto-Relacional (ORM):** Gestión de usuarios, historial de peticiones y estados de aprobación mediante entidades y repositorios JPA en la base de datos *PostgreSQL*.
> - **DTOs y Error Handling:** Filtrado de la inmensa cantidad de datos devueltos por los trackers (tamaño, resolución, seeds) para enviarlos limpios al cliente, manejando correctamente excepciones si un servicio local se cae.

### Seguridad, Asincronía y Pruebas

> [!important] Seguridad y Arquitectura Asíncrona
> - **Testing (JUnit, Mockito, TestContainers):** Validación de la lógica del orquestador y simulaciones de la conexión hacia la red de *Docker Compose*.
> - **Eventos Asíncronos (Spring Events):** Manejo del flujo post-descarga, como disparar notificaciones o enviar órdenes a *Bazarr* para buscar subtítulos sin bloquear la aplicación web.
> - **Spring Security (JWT):** Creación de roles (*Administrador* vs *Invitado*) para evitar el acceso no autorizado a los puertos de los servicios internos.

### Frontend y Capacidades Móviles

> [!tip] Experiencia de Usuario e Integración Nativa
> - **Frontend Hooks y Routing:** Gestión del estado de las búsquedas en la web y enrutamiento seguro de las vistas administrativas del portal.
> - **Expo Sensors (Móvil):** Uso de los sensores del teléfono (ej. acelerómetro) para proponer contenido aleatorio al agitar el dispositivo, aplicando la teoría de integraciones con hardware nativo.
