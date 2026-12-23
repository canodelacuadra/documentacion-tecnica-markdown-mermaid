# 07 · Gestión de proyecto: Gantt, mindmap y gitGraph

> **Objetivo del bloque:** documentar la planificación (tiempo), el alcance (ideas) y el control de versiones (ramas) de un proyecto de software.

## Índice del bloque

1. [¿Para qué sirve cada uno?](#1-para-qué-sirve-cada-uno)
2. [Gantt: planificación](#2-gantt-planificación)
3. [Mindmap: alcance e ideas](#3-mindmap-alcance-e-ideas)
4. [GitGraph: versiones y ramas](#4-gitgraph-versiones-y-ramas)
5. [Errores típicos](#5-errores-típicos)
6. [Ejercicios](#6-ejercicios)
7. [Chuleta del bloque](#7-chuleta-del-bloque)

---

## 1. ¿Para qué sirve cada uno?

| Diagrama | Responde a… | Fase del módulo 2 |
|---|---|---|
| `gantt` | ¿Qué tareas hay y cuándo ocurren? | Planificación |
| `mindmap` | ¿Qué abarca el proyecto? | Requisitos y análisis |
| `gitGraph` | ¿Cómo evolucionó el código? | Implementación y control de versiones |

---

## 2. Gantt: planificación

```mermaid
gantt
    title Plan del proyecto Tienda web
    dateFormat YYYY-MM-DD
    axisFormat %d/%m
    excludes weekends

    section Análisis
    Requisitos            :done, a1, 2026-01-07, 5d
    Casos de uso          :active, a2, after a1, 3d

    section Diseño
    Modelo de datos       :d1, after a2, 4d
    Prototipo UI          :d2, after a2, 4d

    section Desarrollo
    Backend               :crit, dev1, after d1, 10d
    Frontend              :dev2, after d2, 10d

    section Pruebas
    Integración           :t1, after dev1, 5d
    Entrega               :milestone, m1, after t1, 0d
```

### Sintaxis de una tarea

```text
Nombre de la tarea : etiquetas, id, inicio, duración
```

| Parte | Ejemplos | Notas |
|---|---|---|
| Etiquetas | `done`, `active`, `crit`, `milestone` | Opcionales |
| Id | `a1`, `dev1` | Para referenciarla con `after` |
| Inicio | `2026-01-07` o `after a1` | Fecha o dependencia |
| Duración | `5d`, `2w` o una fecha fin | Días, semanas o fin explícito |

### Configuración de cabecera

| Línea | Significado |
|---|---|
| `title ...` | Título del diagrama |
| `dateFormat YYYY-MM-DD` | Formato en que escribes las fechas |
| `axisFormat %d/%m` | Formato en que se muestran |
| `excludes weekends` | Oculta sábados y domingos |
| `todayMarker off` | Oculta la línea de «hoy» |

> Si no indicas fecha de inicio, el Gantt empieza en el día actual.

---

## 3. Mindmap: alcance e ideas

```mermaid
mindmap
  root((Módulo 2))
    Análisis
      Requisitos
      Casos de uso
    Diseño
      UML
      Base de datos
    Desarrollo
      Programación
      Mermaid
    Pruebas
      Unitarias
      Integración
```

### Reglas

- La primera línea después de `mindmap` es la **raíz**.
- La **jerarquía se define por la sangría**, no por flechas. Usa siempre el mismo número de espacios (nunca mezcles tabuladores y espacios).
- Cada línea es un nodo; los hijos se escriben más indentados que el padre.

### Formas

| Sintaxis | Forma |
|---|---|
| `root((Texto))` | Círculo |
| `nodo(Texto)` | Rectángulo redondeado |
| `nodo[Texto]` | Rectángulo |
| `nodo{{Texto}}` | Hexágono |
| `nodo))Texto((` | Estallido |
| `nodo)Texto(` | Nube |

---

## 4. GitGraph: versiones y ramas

```mermaid
gitGraph
    commit id: "Versión inicial"
    branch develop
    checkout develop
    commit id: "Login"
    branch feature-diagramas
    checkout feature-diagramas
    commit id: "Añade Mermaid"
    checkout develop
    merge feature-diagramas
    checkout main
    merge develop tag: "v1.0"
```

### Comandos

| Comando | Efecto |
|---|---|
| `commit` | Nuevo commit en la rama actual |
| `commit id: "texto"` | Commit con etiqueta |
| `commit type: HIGHLIGHT` | Commit resaltado |
| `branch nombre` | Crea una rama |
| `checkout nombre` | Cambia a esa rama (mueve el HEAD) |
| `merge nombre` | Fusiona la rama en la actual |
| `merge nombre tag: "v1.0"` | Fusiona y etiqueta |

> El commit siempre cae en la **rama actual**: acuérdate de `checkout` antes de cambiar de rama, igual que en Git de verdad.

---

## 5. Errores típicos

| # | Diagrama | Error | Ejemplo que falla | Solución |
|---|----------|-------|-------------------|----------|
| 1 | Gantt | Formato de fecha incoherente | `dateFormat YYYY-MM-DD` con `07/01/2026` | Escribir `2026-01-07` |
| 2 | Gantt | `after` de un id inexistente | `after z9` | Referenciar un id definido antes |
| 3 | Gantt | Tarea sin duración | `Tarea : a1, 2026-01-07` | Añadir `, 5d` |
| 4 | Gantt | Campos separados sin comas | `Tarea :a1 2026-01-07 5d` | `Tarea :a1, 2026-01-07, 5d` |
| 5 | Mindmap | Mezclar tabs y espacios | sangría inconsistente | Mismos espacios en todo el archivo |
| 6 | Mindmap | Paréntesis sin cuidado en la etiqueta | `nodo(Calcular (total))` | Evita paréntesis internos o usa otra forma |
| 7 | GitGraph | Commit en la rama equivocada | `branch develop` + `commit` sin `checkout` | `checkout develop` antes |
| 8 | GitGraph | `merge` de una rama que no existe | `merge feature` | Crear la rama con `branch feature` |

---

## 6. Ejercicios

### Ejercicio 1 · Planifica un proyecto

Crea un Gantt de un proyecto web de 5 semanas:

- **Análisis** (semana 1): requisitos y diseño.
- **Desarrollo** (semanas 2–3): backend y frontend en paralelo.
- **Pruebas** (semana 4).
- **Entrega** (semana 5) como milestone.

Usa `after`, una sección por fase y marca las pruebas como críticas.

<details>
<summary>Ver solución</summary>

```mermaid
gantt
    title Proyecto web en 5 semanas
    dateFormat YYYY-MM-DD
    axisFormat %d/%m
    excludes weekends

    section Análisis
    Requisitos        :a1, 2026-01-05, 3d
    Diseño            :a2, after a1, 2d

    section Desarrollo
    Backend           :dev1, after a2, 10d
    Frontend          :dev2, after a2, 10d

    section Pruebas
    Pruebas           :crit, t1, after dev1, 5d

    section Entrega
    Entrega           :milestone, m1, after t1, 0d
```

</details>

### Ejercicio 2 · Mindmap del módulo

Dibuja un mindmap con raíz `IFCD0210` y tres ramas: `Análisis`, `Desarrollo`, `Pruebas`, cada una con al menos dos hijos.

<details>
<summary>Ver solución</summary>

```mermaid
mindmap
  root((IFCD0210))
    Análisis
      Requisitos
      Diseño
    Desarrollo
      Programación
      Mermaid
    Pruebas
      Unitarias
      Integración
```

</details>

### Ejercicio 3 · Flujo de ramas

Representa con `gitGraph`:

1. Commit inicial en `main`.
2. Rama `develop`.
3. Rama `feature-login`, con dos commits.
4. `merge` de `feature-login` en `develop`.
5. `merge` de `develop` en `main` etiquetado `v1.0`.

<details>
<summary>Ver solución</summary>

```mermaid
gitGraph
    commit id: "inicio"
    branch develop
    checkout develop
    branch feature-login
    checkout feature-login
    commit id: "formulario"
    commit id: "validación"
    checkout develop
    merge feature-login
    checkout main
    merge develop tag: "v1.0"
```

</details>

### Ejercicio 4 · Corrige cada diagrama

```text
gantt
    dateFormat DD-MM-YYYY
    section Fase
    Tarea A :a1, 2026-01-07, 5d
    Tarea B :b1, after z9, 3d
```

<details>
<summary>Ver solución</summary>

1. `dateFormat DD-MM-YYYY` no coincide con `2026-01-07` → o cambias el formato a `YYYY-MM-DD` o la fecha a `07-01-2026`.
2. `after z9` referencia un id inexistente → `after a1`.

```mermaid
gantt
    title Corregido
    dateFormat YYYY-MM-DD
    section Fase
    Tarea A :a1, 2026-01-07, 5d
    Tarea B :b1, after a1, 3d
```

</details>

### Ejercicio 5 · Reto: documenta estos apuntes

Haz un Gantt breve de cómo se crearon estos apuntes (fundamentos → flowchart → UML → ER → gestión → chuleta) y un `gitGraph` con una rama por bloque.

<details>
<summary>Ver solución (una de muchas)</summary>

```mermaid
gantt
    title Creación de los apuntes
    dateFormat YYYY-MM-DD
    section Bloques
    Fundamentos      :b1, 2026-12-01, 2d
    Flowchart        :b2, after b1, 3d
    UML              :b3, after b2, 4d
    ER               :b4, after b3, 2d
    Gestión          :b5, after b4, 2d
    Chuleta          :b6, after b5, 1d
```

```mermaid
gitGraph
    commit id: "inicio"
    branch fundamentos
    checkout fundamentos
    commit id: "01"
    checkout main
    merge fundamentos
    branch flowchart
    checkout flowchart
    commit id: "02"
    checkout main
    merge flowchart tag: "v1.0"
```

</details>

---

## 7. Chuleta del bloque

| Necesito… | Escribo… |
|---|---|
| Gantt | `gantt` + `dateFormat` + `section` + tareas |
| Tarea con fechas | `Nombre :id, 2026-01-07, 5d` |
| Tarea encadenada | `Nombre :id, after otroId, 3d` |
| Hito | `Entrega :milestone, m1, after t1, 0d` |
| Tarea crítica | `:crit, id, ...` |
| Ocultar fines de semana | `excludes weekends` |
| Mindmap | `mindmap` + raíz + hijos indentados |
| GitGraph | `gitGraph` + `commit` / `branch` / `checkout` / `merge` |
| Etiquetar una versión | `merge develop tag: "v1.0"` |
