---
title: "Capítulo 2: Diseño de Bases de Datos con el Modelo Entidad-Relación (ER)"
curso: "Base de Datos"
semana: 2
capitulo: 2
tags:
  - base-de-datos
  - modelo-er
  - diseno-conceptual
  - relaciones
  - entidades-debiles
  - jerarquias-clases
---

# 📐 Capítulo 2: Diseño de Bases de Datos con el Modelo Entidad-Relación (ER)

> [!abstract] Resumen del Capítulo 2
> Se centra en el **Diseño conceptual de bases de datos utilizando el modelo Entidad-Relación (ER)**. Este modelo de alto nivel o semántico permite traducir los requisitos del mundo real en una descripción gráfica, precisa y comprensible para diseñar el esquema lógico de la base de datos.
>
> A continuación se detallan de forma exhaustiva todos los conceptos, reglas, fórmulas matemáticas y notaciones gráficas del modelo.

---

## 🗺️ Mapa de Notación Gráfica del Modelo ER

```mermaid
graph TD
    classDef entidad fill:#1e3a8a,stroke:#3b82f6,stroke-width:2px,color:#fff;
    classDef relacion fill:#065f46,stroke:#10b981,stroke-width:2px,color:#fff;
    classDef atributo fill:#831843,stroke:#ec4899,stroke-width:2px,color:#fff;
    classDef jerarquia fill:#7c2d12,stroke:#f97316,stroke-width:2px,color:#fff;

    ER["Símbolos Gráficos ER"]
    ER --> Rect["Rectángulo<br><b>Conjunto de Entidades</b>"]:::entidad
    ER --> Rombo["Rombo<br><b>Conjunto de Relaciones</b>"]:::relacion
    ER --> Ovalo["Óvalo<br><b>Atributo</b>"]:::atributo
    ER --> Triang["Triángulo ISA<br><b>Jerarquía de Clases</b>"]:::jerarquia

    Rect -.-> RectDoble["Doble Borde / Borde Grueso<br><b>Entidad Débil</b>"]:::entidad
    Rombo -.-> RomboDoble["Doble Borde / Borde Grueso<br><b>Relación Identificadora</b>"]:::relacion
    Ovalo -.-> OvaloSub["Texto Subrayado Continuo<br><b>Clave Principal (PK)</b>"]:::atributo
    Ovalo -.-> OvaloDisc["Texto Subrayado Discontinuo<br><b>Clave Parcial (Discriminador)</b>"]:::atributo
```

| Elemento Gráfico            |    Notación Estándar     | Significado en el Modelo ER                                            |
| :-------------------------- | :----------------------: | :--------------------------------------------------------------------- |
| **Conjunto de Entidades**   |     `[ Rectángulo ]`     | Colección de objetos del mundo real distinguibles entre sí.            |
| **Conjunto de Relaciones**  |       `⟨ Rombo ⟩`        | Asociación entre dos o más conjuntos de entidades.                     |
| **Atributo**                |       `( Óvalo )`        | Propiedad descriptiva de una entidad o relación.                       |
| **Clave Principal (PK)**    |  `( <u>Subrayado</u> )`  | Atributo identificador unívoco de una entidad.                         |
| **Clave Parcial**           | `( - - Subrayado - - )`  | Discriminador de una entidad débil.                                    |
| **Entidad Débil**           | `[[ Doble Rectángulo ]]` | Entidad dependiente que carece de clave primaria propia.               |
| **Relación Identificadora** |    `⟪ Doble Rombo ⟫`     | Relación que conecta una entidad débil con su propietaria.             |
| **Restricción de Clave**    |     `───► (Flecha)`      | Participación en **como máximo una** relación (lado "1").              |
| **Participación Total**     |  `━━━━━ (Línea Gruesa)`  | Obligatoriedad: **al menos una** relación para toda entidad.           |
| **Jerarquía (ISA)**         |   `▲ (Triángulo ISA)`    | Especialización / Generalización con herencia de atributos.            |
| **Agregación**              |  `[ - - Recuadro - - ]`  | Trata una relación y sus entidades como una entidad de orden superior. |

---

## 📌 I. Conceptos Fundamentales: Entidades, Atributos y Claves

```
┌─────────────────────────────────────────────────────────────┐
│                       [ EMPLEADOS ]                         │
│                             │                               │
│         ┌───────────────────┼───────────────────┐           │
│         ▼                   ▼                   ▼           │
│   ( <u>num_ssn</u> )     ( nombre )          ( salario )        │
│    (Clave PK)          (Atributo)          (Atributo)       │
└─────────────────────────────────────────────────────────────┘
```

1. **Entidad:**  
   Es un objeto del mundo real que puede distinguirse de otros objetos (por ejemplo, un empleado específico, un departamento o un artículo).
2. **Conjunto de Entidades (_Entity Set_):**  
   Es una colección de entidades similares. Cabe destacar que estos conjuntos **no tienen por qué ser estrictamente disjuntos**.
   - **Representación gráfica:** Se representa mediante un **rectángulo**.
3. **Atributo:**  
   Es una propiedad descriptiva de cada entidad perteneciente a un conjunto de entidades.
   - **Representación gráfica:** Se representa mediante un **óvalo** conectado al rectángulo del conjunto de entidades.
4. **Dominio:**  
   Es el conjunto de valores posibles y válidos que puede tomar un atributo dado (ej. enteros, cadenas de caracteres, fechas).
5. **Clave (Clave Candidata):**  
   Es un conjunto mínimo de atributos cuyos valores identifican de manera unívoca a cada entidad dentro de un conjunto de entidades.
6. **Clave Principal (_Primary Key_):**  
   Es la clave candidata elegida explícitamente por el diseñador de la base de datos para identificar unívocamente a las entidades del conjunto.
   - **Representación gráfica:** El nombre del atributo aparece **subrayado con línea continua** dentro de su óvalo.

---

## 🔗 II. Las Relaciones y los Conjuntos de Relaciones

### 1. Definición Formal y Matemática

> [!info] Definición de Conjunto de Relaciones
> Una **relación** es una asociación entre dos o más entidades.  
> Un **conjunto de relaciones (_Relationship Set_)** es un conjunto de relaciones similares. Matemáticamente, se define como un conjunto de $n$-tuplas:
>
> $$\{(e_1, e_2, \dots, e_n) \mid e_1 \in E_1, e_2 \in E_2, \dots, e_n \in E_n\}$$
>
> Donde cada $e_i$ es una entidad que pertenece al conjunto de entidades $E_i$.

- **Representación gráfica:** Se representa mediante un **rombo** conectado por líneas a los conjuntos de entidades participantes.

---

### 2. Atributos Descriptivos y Roles

```mermaid
graph LR
    Emp["[ Empleados ]"] --- Rel["⟨ Trabaja_En ⟩"]
    Rel --- Dep["[ Departamentos ]"]
    Rel --- Atr["( desde_fecha )<br><i>Atributo Descriptivo</i>"]
```

- **Atributos Descriptivos:**  
  Son atributos asociados directamente al **conjunto de relaciones** y no a las entidades individuales. Se utilizan para registrar información acerca del vínculo mismo (por ejemplo, la fecha `desde_fecha` en la cual un empleado comenzó a trabajar en un departamento).
  - _Representación gráfica:_ Se asocian al rombo de la relación utilizando un **óvalo conectado directamente al rombo**.

- **Papeles (_Roles_) e Indicadores de Papel:**  
  Identifican la función específica que desempeña una entidad dentro de una relación. Son indispensables cuando una relación asocia entidades pertenecientes al **mismo conjunto de entidades (relaciones recursivas / unarias)**.
  - _Representación gráfica:_ Se indican escribiendo **etiquetas de texto** (por ejemplo, _supervisor_ y _subordinado_) sobre las líneas que conectan la entidad con el rombo.

```
       ┌────────────────── [ Empleados ] ──────────────────┐
       │ (supervisor)                        (subordinado) │
       ▼                                                   ▼
       └────────────────► ⟨ Supervisa ⟩ ◄──────────────────┘
```

---

## 🎯 III. Restricciones de Clave (_Key Constraints_)

> [!note] Regla de la Flecha ($\rightarrow$)
> Limitan el número de relaciones en las que puede participar una entidad en un ejemplar admisible.  
> Gráficamente, **se representan mediante una flecha ($\rightarrow$)** que va desde el conjunto de entidades hacia la relación.
>
> **Significado:** Dada una entidad del conjunto con flecha, se puede determinar de manera unívoca la relación en la que aparece (es decir, participa **como máximo en una** relación).

### Tipos de Cardinalidad Estándar

```mermaid
graph LR
    subgraph NM["Muchos a Muchos (N:M)"]
        E1["[ Empleados ]"] --- R1["⟨ Trabaja_En ⟩"] --- D1["[ Departamentos ]"]
    end
    subgraph N1["Muchos a Uno (N:1) / Uno a Muchos (1:N)"]
        E2["[ Empleados ]"] --- R2["⟨ Dirige ⟩"]
        D2["[ Departamentos ]"] -->|Flecha| R2
    end
    subgraph U1["Uno a Uno (1:1)"]
        E3["[ Empleados ]"] -->|Flecha| R3["⟨ Dirige_Exclusivo ⟩"]
        D3["[ Departamentos ]"] -->|Flecha| R3
    end
```

| Tipo de Cardinalidad        |   Notación Gráfica    | Significado Semántico                                                                                                                         | Ejemplo Típico                                                                                                    |
| :-------------------------- | :-------------------: | :-------------------------------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------- |
| **Varias a Varias ($N:M$)** |  `E ─── ⟨ R ⟩ ─── D`  | **Sin flechas.** Una entidad de $E$ puede asociarse con muchas de $D$, y viceversa.                                                           | Un empleado trabaja en varios departamentos; un departamento tiene muchos empleados.                              |
| **Una a Varias ($1:N$)**    | `E ─── ⟨ R ⟩ ◄─── D`  | **Flecha en el lado "Uno" ($D$).** Cada entidad en $D$ participa como máximo en una relación; cada entidad en $E$ puede participar en muchas. | Cada departamento tiene como máximo un director ($D \rightarrow R$), pero un empleado ($E$) puede dirigir varios. |
| **Una a Una ($1:1$)**       | `E ───► ⟨ R ⟩ ◄─── D` | **Flechas en ambos lados ($E$ y $D$).** Cada entidad de ambos conjuntos participa como máximo en una relación.                                | Un empleado dirige como máximo un departamento, y cada departamento tiene como máximo un director.                |

> [!important] Restricciones de Clave en Relaciones Ternarias
> Si un conjunto de entidades $E$ tiene una restricción de clave en una relación ternaria $R$ (que asocia $E, B, C$), significa que **cada entidad en $E$ aparecerá como máximo en una relación de $R$** (dados $B$ y $C$, la entidad $E$ está determinada de forma unívoca).  
> _Gráficamente:_ Se traza una flecha de $E$ apuntando a $R$.

---

## 🔒 IV. Restricciones de Participación (_Participation Constraints_)

Determinan si la existencia de una entidad requiere obligatoriamente su inclusión en el conjunto de relaciones.

```mermaid
graph LR
    subgraph PT["Participación Total (Obligatoria)"]
        Dep["[ Departamentos ]"] ==>|Línea Gruesa| Dir["⟨ Dirige ⟩"]
    end
    subgraph PP["Participación Parcial (Opcional)"]
        Emp["[ Empleados ]"] --->|Línea Fina| Dir
    end
```

| Tipo de Participación     |       Representación Gráfica       | Definición y Regla                                                                                                                           |
| :------------------------ | :--------------------------------: | :------------------------------------------------------------------------------------------------------------------------------------------- |
| **Participación Total**   | **Línea gruesa (o doble)** `━━━━━` | Exige que **cada entidad** del conjunto participe en **al menos una** relación. No pueden existir entidades huérfanas sin relación asociada. |
| **Participación Parcial** |  **Línea fina estándar** `─────`   | Permite la existencia de entidades que no participen en ninguna relación (participación en **cero o más** relaciones).                       |

> [!tip] Combinación de Restricción de Clave y Participación
>
> - **Línea fina + Flecha:** Participa como máximo en 1 (es decir, **0 o 1** relaciones).
> - **Línea gruesa + Sin flecha:** Participa en al menos 1 (es decir, **1 o más** relaciones).
> - **Línea gruesa + Flecha:** Participa en al menos 1 y como máximo 1 (es decir, **exactamente 1** relación obligatoria).

---

## 🧱 V. Conjuntos de Entidades Débiles (_Weak Entities_)

> [!warning] Concepto Fundamental
> Un **conjunto de entidades débiles** es aquel que **no contiene entre sus propios atributos una clave principal** que permita identificar a sus entidades de forma unívoca en el sistema.

```mermaid
graph LR
    Emp["[ EMPLEADOS ]<br><i>Entidad Propietaria (Fuerte)</i><br><u>num_ssn</u>"] --- RelIdent["⟪ Depende_De ⟫<br><i>Relación Identificadora</i><br>(Línea/Borde Grueso)"]
    RelIdent ==> Depen["[[ DEPENDIENTES ]]<br><i>Entidad Débil</i><br>- - nombre_dep - -<br>edad, parentesco"]
```

### Reglas y Restricciones Estrictas

1. **Identificación Compuesta:**  
   Cada entidad débil solo puede identificarse combinando:
   - Su **clave parcial (_discriminador_)**: atributo propio subrayado con **línea discontinua**.
   - La **clave principal de la entidad propietaria identificadora**.
2. **Cardinalidad Obligatoria ($1:N$):**  
   El conjunto propietario y el débil participan en una relación de **una a varias**: un propietario puede tener muchos dependientes débiles, pero cada dependiente débil pertenece a **exactamente un** propietario.
3. **Participación Total:**  
   El conjunto de entidades débiles debe tener obligatoriamente **participación total** (línea gruesa) en su relación identificadora.
4. **Eliminación en Cascada (_Cascade Delete_):**  
   Si se elimina una entidad propietaria, el sistema debe eliminar en cascada todas las entidades débiles asociadas.
5. **Representación Gráfica:**
   - El rectángulo de la **entidad débil** se dibuja con **doble contorno o línea gruesa/oscura**.
   - El rombo de la **relación identificadora** se dibuja con **doble contorno o línea gruesa/oscura**.
   - La **clave parcial** se subraya con una **línea discontinua** dentro de su óvalo.

---

## 🌳 VI. Jerarquías de Clases (Especialización y Generalización)

Permite organizar las entidades de un conjunto en **subclases** organizadas jerárquicamente.

```mermaid
graph TD
    Super["[ EMPLEADOS ]<br><u>num_ssn</u>, nombre, salario"]
    Tri["▲ Relación ES (ISA)"]
    Sub1["[ Asalariados ]<br>tarifa_mensual"]
    Sub2["[ Por_Horas ]<br>tarifa_hora, horas_trabajadas"]

    Super --- Tri
    Tri --- Sub1
    Tri --- Sub2
```

> [!info] Mecanismo de Herencia
> Las subclases **heredan automáticamente todos los atributos** y todas las relaciones de la superclase, además de poseer sus propios atributos y relaciones específicas. Se representa con un triángulo etiquetado como **ES** (o _ISA_, _"is a"_).

---

### Procesos de Diseño

| Proceso             |        Dirección         | Descripción                                                                                                                              |
| :------------------ | :----------------------: | :--------------------------------------------------------------------------------------------------------------------------------------- |
| **Especialización** | _Top-Down_ (Descendente) | Se identifican subconjuntos en una superclase existente que comparten características distintivas para modelar subclases especializadas. |
| **Generalización**  | _Bottom-Up_ (Ascendente) | Se identifican atributos y relaciones comunes entre varios conjuntos de entidades para agruparlos en una nueva superclase generalizada.  |

---

### Restricciones de las Jerarquías

#### 1. Restricción de Solapamiento (_Overlap Constraint_)

- Determina si dos subclases pueden contener simultáneamente a la misma entidad.
- **Por defecto:** Se asume que las subclases **no se solapan (son disjuntas / excluyentes)**.
- **Explícito:** Si se permite, se anota en el diagrama: `SubclaseA SOLAPA SubclaseB` (o _Overlap_).

#### 2. Restricción de Cobertura (_Coverage Constraint_)

- Determina si la unión de las subclases incluye a todas las entidades de la superclase.
- **Por defecto:** Se asume que **no hay cobertura total (es parcial)**: pueden existir entidades en la superclase que no pertenezcan a ninguna subclase.
- **Explícito:** Si es total, se anota en el diagrama: `SubclaseA Y SubclaseB CUBREN Superclase` (o _Cover / Total_).

---

### Matriz de Combinaciones en Jerarquías

|                                                      | **Disjunta (_Disjoint_)** [Por defecto]               | **Solapada (_Overlap_)** [Explícito]                             |
| :--------------------------------------------------- | :---------------------------------------------------- | :--------------------------------------------------------------- |
| **Parcial (_Partial_)**<br>[Por defecto]             | Una entidad pertenece a **0 o a lo sumo 1** subclase. | Una entidad puede pertenecer a **0, 1 o varias** subclases.      |
| **Total / Cobertura (_Total Cover_)**<br>[Explícito] | Una entidad pertenece a **exactamente 1** subclase.   | Una entidad debe pertenecer a **al menos 1** subclase (1 o más). |

---

## 📦 VII. Agregación (_Aggregation_)

> [!abstract] Definición de Agregación
> Característica del modelo ER que permite modelar relaciones entre un conjunto de entidades y un **conjunto de relaciones completo**. Se utiliza cuando se necesita conectar una entidad o relación con una asociación previa, tratándola como una entidad de orden superior.

```mermaid
graph LR
    subgraph Agregacion["  Recuadro de Línea Discontinua (Agregación)  "]
        Emp["[ Empleados ]"] --- Trab["⟨ Trabaja_En ⟩"] --- Proy["[ Proyectos ]"]
    end

    Agregacion --- Mon["⟨ Monitoriza ⟩"] --- Maq["[ Maquinaria ]"]
```

### Características y Uso

1. **Representación Gráfica:**  
   Se dibuja un **cuadro de línea discontinua** que engloba al conjunto de relaciones y a todos los conjuntos de entidades que participan en él. Este bloque actúa conceptualmente como una entidad ante otros rombos de relación.
2. **¿Cuándo usarla frente a relaciones ternarias?**  
   Se utiliza cuando existen **restricciones de integridad** (como restricciones de clave o participación) o **atributos descriptivos** que pertenecen directamente a la relación agregada y no a las entidades individuales participantes, algo imposible de expresar con rigor mediante una simple relación ternaria.

---
