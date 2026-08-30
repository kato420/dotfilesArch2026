# Clase 1: Introducción a los SGBD y el Modelo Relacional

> [!abstract] Resumen del Capítulo 1
> Sienta las bases conceptuales para entender **qué es una base de datos**, cómo se organiza la información y por qué es fundamental contar con un software especializado para su gestión en lugar de utilizar los sistemas de archivos tradicionales.
>
> A continuación, se estructuran los conceptos clave omitiendo el contexto histórico y enfocándose en la estructura conceptual.

---

## I. ¿Por qué usamos un SGBD? (Frente a Sistemas de Archivos)

> [!info] Definición: SGBD / DBMS
> Un **Sistema Gestor de Bases de Datos (SGBD)** es un software diseñado para colaborar en el almacenamiento, mantenimiento y uso de grandes conjuntos de datos.
>
> _La alternativa tradicional:_ Guardar la información en archivos del sistema operativo y escribir código de aplicación específico para gestionarlos.

### Inconvenientes del Enfoque Tradicional vs. Solución del SGBD

|   #   | Área / Problema                                         | Sistema de Archivos Tradicional                                                                                                                                      | Solución con SGBD                                                                                                                                                                |
| :---: | :------------------------------------------------------ | :------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **1** | **Gestión de almacenamiento físico y acceso eficiente** | Cuando el tamaño de los datos es masivo (ej. cientos de GB), no caben en memoria y se guardan en disco/cinta. La aplicación debe leer secuencialmente todo el disco. | Emplea técnicas sofisticadas (como los **índices**) para recuperar la información de manera extremadamente rápida sin lecturas secuenciales completas.                           |
| **2** | **Integridad y Seguridad de los datos**                 | Reglas de negocio (ej. _"salario no supera presupuesto"_) y restricciones de acceso deben codificarse manualmente en cada programa.                                  | Permite especificar **restricciones de integridad** y **controles de acceso** centralizados en el esquema, rechazando automáticamente operaciones corruptas o no autorizadas.    |
| **3** | **Acceso concurrente y tolerancia a fallos**            | Si múltiples usuarios modifican un archivo a la vez, los datos quedan en estado inconsistente. Ante fallos (cortes de luz), se pierden datos o quedan dañados.       | Coordina accesos para que se sientan aislados e independientes. Garantiza la vuelta a un estado consistente, deshaciendo transacciones incompletas y asegurando las completadas. |
| **4** | **Tiempo de desarrollo**                                | Alto costo y complejidad al programar manualmente seguridad, almacenamiento y concurrencia.                                                                          | **Reducción del tiempo de desarrollo:** Al delegar estas tareas complejas de bajo nivel al SGBD, el desarrollo es más rápido y el software más robusto.                          |

---

## II. El Modelo de Datos y el Modelo Relacional

> [!note] Fundamento
> Para representar una empresa real en el sistema, el SGBD requiere de una estructura lógica que traduzca la realidad en datos organizados:
>
> - **Modelo de datos:** Conjunto de estructuras descriptivas de datos de alto nivel que oculta muchos detalles de almacenamiento de bajo nivel.
> - **Modelo relacional de datos:** _(Edgar Codd, 1970)_ Modelo dominante en la industria. Cada base de datos se percibe simplemente como un conjunto de **relaciones** (representadas de forma tabular como tablas con filas y columnas).

### Conceptos Esenciales del Modelo Relacional

```mermaid
graph TD
    BD["Base de Datos Relacional<br>(Conjunto de relaciones)"] --> Relacion["Relación (Tabla)"]
    Relacion --> Esquema["Esquema de la Relación<br>(Plantilla lógica / Columnas)"]
    Relacion --> Ejemplar["Ejemplar de la Relación<br>(Instantánea temporal / Tuplas)"]
    Esquema --> Atributos["Campos / Atributos + Dominios"]
    Esquema --> Grado["Grado / Aridad (N° de campos)"]
    Ejemplar --> Tuplas["Tuplas / Filas únicas"]
    Ejemplar --> Cardinalidad["Cardinalidad (N° de tuplas)"]
```

| Concepto                                             | Descripción                                            | Detalle / Reglas                                                                                                                                                                            |
| :--------------------------------------------------- | :----------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **1. Relación (_Relation_)**                         | Estructura central del modelo.                         | Consta de un **esquema de relación** y un **ejemplar de relación**. Conceptualmente se visualiza como una **tabla**.                                                                        |
| **2. Esquema de la relación (_Relation Schema_)**    | La "plantilla" o descripción lógica de la relación.    | Especifica: <br>• El **nombre de la relación**.<br>• El nombre de cada **campo** (atributo o columna).<br>• El **dominio** de cada campo (tipo de dato asociado que restringe los valores). |
| **3. Ejemplar de la relación (_Relation Instance_)** | "Instantánea" de la tabla en un momento temporal dado. | Compuesta por un conjunto de **tuplas** (registros o filas). Cada tupla debe tener exactamente el número de campos definido en el esquema.                                                  |
| **4. La regla de unicidad**                          | Propiedad matemática de conjuntos.                     | En el modelo relacional puro, es un _conjunto_ matemático de tuplas: **no existen dos tuplas idénticas** y el orden de las filas no es significativo.                                       |
| **5. Grado (o Aridad)**                              | Dimensión horizontal.                                  | Es el **número de campos (columnas)** que especifica el esquema de la relación.                                                                                                             |
| **6. Cardinalidad**                                  | Dimensión vertical.                                    | Es el **número de tuplas (filas)** que contiene un ejemplar en un momento determinado.                                                                                                      |
| **7. Base de datos relacional**                      | Conjunto global.                                       | Conjunto de relaciones con nombres diferentes, cuyo **esquema de base de datos** es el conjunto de esquemas de todas sus relaciones.                                                        |
| **8. Restricciones de Integridad (RI)**              | Reglas del negocio centralizadas.                      | Condiciones definidas en el esquema para garantizar datos válidos (ej. restricciones de dominio o unicidad de claves), permitiendo al SGBD rechazar violaciones.                            |

> [!example] Ejemplo de Esquema
> `Alumnos(ide: string, nombre: string, usuario: string, edad: integer, nota: real)`

---

## III. Niveles de Abstracción e Independencia de Datos

> [!quote] Problema de la Brecha Semántica
> La distancia entre cómo un usuario final concibe su negocio (alumnos, asignaturas, inscripciones) y cómo el hardware almacena los datos en disco (sectores, bytes, cilindros) es muy grande. El SGBD la resuelve mediante **tres niveles de abstracción**.

### Los Tres Niveles de Abstracción

```
┌─────────────────────────────────────────────────────────────┐
│ 3. Esquema Externo (Vistas) - Vistas personalizadas         │
└──────────────────────────────┬──────────────────────────────┘
                               ▼
┌─────────────────────────────────────────────────────────────┐
│ 2. Esquema Conceptual (Lógico) - Estructura global/tablas    │
└──────────────────────────────┬──────────────────────────────┘
                               ▼
┌─────────────────────────────────────────────────────────────┐
│ 1. Esquema Físico - Almacenamiento en disco e índices        │
└─────────────────────────────────────────────────────────────┘
```

1. **Esquema Físico (_Physical Schema_):**
   - _Nivel más bajo._
   - Describe cómo se almacenan realmente las relaciones en el disco: organización de archivos (montículos, ordenados, etc.) e **índices** para acelerar el acceso.
2. **Esquema Conceptual (o Lógico):**
   - _Nivel intermedio._
   - Describe todos los datos en términos del modelo del SGBD (relaciones, campos y tipos de datos) ocultando los detalles físicos. Su creación se conoce como **diseño conceptual de bases de datos**.
3. **Esquema Externo (o de Vistas):**
   - _Nivel más alto._
   - Define cómo grupos específicos de usuarios/aplicaciones ven los datos mediante **vistas** (tablas virtuales generadas por consultas). Permite ocultar campos sensibles por seguridad o simplificar la interfaz.

---

### Independencia con Respecto a los Datos

> [!tip] Gran Ventaja de la Arquitectura de 3 Niveles

- **Independencia Lógica:**
  - Protege a las aplicaciones de modificaciones en la estructura lógica (esquema conceptual).
  - _Ejemplo:_ Si se divide una tabla en dos para normalizarla, se redefine la vista en el esquema externo con el formato antiguo y las aplicaciones siguen funcionando sin alterar su código.
- **Independencia Física:**
  - Aísla al esquema conceptual (y aplicaciones) de cambios en el almacenamiento físico (esquema físico).
  - _Ejemplo:_ Reorganizar archivos en disco o añadir/eliminar índices para mejorar eficiencia sin reescribir una sola línea de código de las aplicaciones.

---

## IV. Consultas y Transacciones (WAL, Concurrencia y Recuperación)

### 1. Consultas (_Queries_)

- **Definición:** Preguntas relativas a los datos formuladas mediante un **lenguaje de consultas** especializado (como SQL).
- **Naturaleza Declarativa:** El usuario especifica _qué_ información desea obtener y el SGBD decide procedimentalmente la manera más eficiente de calcular la respuesta (**optimización de consultas**).

---

### 2. Transacciones

> [!info] Definición de Transacción
> Cualquier ejecución de un programa de usuario en un SGBD que accede o modifica los datos de la base de datos.

El SGBD asegura la consistencia de estas transacciones bajo las siguientes propiedades y mecanismos:

#### Propiedades y Mecanismos Clave

- **Atomicidad (_Atomicity_):**
  - Garantía de **"todo o nada"**.
  - Si una transacción se interrumpe a la mitad, el SGBD tiene la capacidad de **deshacer (_undo_)** sus efectos para evitar estados inconsistentes.

- **Durabilidad (_Durability_):**
  - Garantiza que una vez que una transacción se completa con éxito, sus efectos se preservan de manera **permanente en el disco**, incluso si el sistema experimenta una caída inmediatamente después.

- **Control de Concurrencia:**
  - Evita que transacciones concurrentes interfieran entre sí mediante un **gestor de transacciones** y un **gestor de bloqueos**.
  - Antes de leer o escribir, la transacción solicita un **bloqueo**:
    - _Compartido:_ Para operaciones de lectura.
    - _Exclusivo:_ Para operaciones de escritura.

- **Registro de Escritura Previa (_Write-Ahead Log, WAL_):**
  - Para deshacer transacciones fallidas o restaurar transacciones completadas tras una caída, el SGBD mantiene un _registro histórico_ (_log_) en disco de todas las modificaciones.

  > [!important] Regla WAL
  > Cualquier acción de escritura debe guardarse en el log en disco **antes** de que la modificación correspondiente se realice físicamente en la base de datos, garantizando que nunca se pierda el rastro de un cambio.

- **Puntos de Revisión (_Checkpoints_):**
  - Operaciones periódicas que sincronizan datos pendientes de escribir en disco para reducir notablemente el tiempo requerido de recuperación tras un reinicio.
