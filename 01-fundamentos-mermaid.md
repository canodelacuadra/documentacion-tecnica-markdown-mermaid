# 01 · Fundamentos de Mermaid y VS Code

> **Objetivo del bloque:** entender qué es Mermaid, dejarlo funcionando en VS Code y saber leer los errores de sintaxis sin frustrarte.

> ¿No conoces Markdown? Empieza por [00 · Documentación técnica y Markdown](00-documentacion-y-markdown.md): aquí damos por sabido cómo se escriben los bloques de código.

## Índice del bloque

1. [¿Qué es Mermaid?](#1-qué-es-mermaid)
2. [¿Por qué usarlo en este módulo?](#2-por-qué-usarlo-en-este-módulo)
3. [Cómo se integra en Markdown](#3-cómo-se-integra-en-markdown)
4. [Configurar VS Code](#4-configurar-vs-code)
5. [Tu primer diagrama](#5-tu-primer-diagrama)
6. [Anatomía de un diagrama](#6-anatomía-de-un-diagrama)
7. [Cómo depurar un diagrama](#7-cómo-depurar-un-diagrama)
8. [Errores típicos](#8-errores-típicos)
9. [Ejercicios](#9-ejercicios)
10. [Chuleta del bloque](#10-chuleta-del-bloque)

---

## 1. ¿Qué es Mermaid?

**Mermaid** es una herramienta que convierte **texto** en **diagramas**. Tú escribes un pequeño lenguaje descriptivo y Mermaid dibuja el diagrama por ti.

Por qué gusta tanto en el mundo profesional:

- **Es texto plano**: vive en un archivo, se versiona con Git, se compara con `diff` y se revisa en un *pull request*.
- **No necesitas un programa de dibujo**: nada de arrastrar cajas con el ratón.
- **Siempre está actualizado**: si cambia el proceso, cambias una línea de texto.
- **Se integra en Markdown**: GitHub, GitLab, Notion y VS Code lo renderizan.

> Idea clave: el diagrama deja de ser una imagen y pasa a ser **código fuente** de la documentación.

---

## 2. ¿Por qué usarlo en este módulo?

El módulo 2 recorre el **ciclo de vida del software**: requisitos, análisis, diseño, implementación, pruebas y gestión del proyecto. En cada fase se produce documentación técnica, y Mermaid permite que esa documentación lleve diagramas mantenibles:

| Fase | Qué se documenta | Tipo de diagrama Mermaid |
|---|---|---|
| Requisitos | Alcance, ideas, funcionalidades | `mindmap`, `flowchart` |
| Análisis | Casos de uso, flujos del sistema | `flowchart` |
| Diseño | Clases, interacciones, estados, datos | `classDiagram`, `sequenceDiagram`, `stateDiagram-v2`, `erDiagram` |
| Implementación | Algoritmos y lógica | `flowchart` |
| Pruebas | Escenarios e interacciones | `sequenceDiagram`, `stateDiagram-v2` |
| Gestión | Planificación y versiones | `gantt`, `gitGraph` |

---

## 3. Cómo se integra en Markdown

Mermaid se escribe dentro de un bloque de código Markdown, indicando la palabra `mermaid` justo después de las tres comillas invertidas:

````markdown
```mermaid
flowchart LR
    A[Inicio] --> B[Fin]
```
````

Resultado:

```mermaid
flowchart LR
    A[Inicio] --> B[Fin]
```

Reglas de oro del bloque:

- Las comillas invertidas son **tres seguidas** (```), no comillas normales.
- La palabra `mermaid` va **en la misma línea** que las comillas de apertura.
- El bloque se cierra con otras tres comillas invertidas.

---

## 4. Configurar VS Code

### Paso 1 · Abre la carpeta

`Archivo → Abrir carpeta…` y selecciona la carpeta de los apuntes.

### Paso 2 · Crea un archivo de prueba

Crea `prueba.md`, pega el ejemplo de la sección 5 y guarda (`Ctrl+S`).

### Paso 3 · Abre la vista previa

| Acción | Atajo |
|---|---|
| Ver preview completo | `Ctrl+Shift+V` |
| Ver preview al lado del código | `Ctrl+K` y luego `V` |

Las versiones recientes de VS Code ya renderizan Mermaid en el preview de Markdown. Si en tu versión aparece el código sin dibujar:

1. Abre el panel **Extensiones** (`Ctrl+Shift+X`).
2. Busca **Markdown Preview Mermaid Support** (autor: *Matt Bierner*).
3. Instálala y recarga la ventana (`Ctrl+Shift+P` → `Developer: Reload Window`).

### Paso 4 · Extensiones opcionales

| Extensión | Para qué |
|---|---|
| **Mermaid Chart** (oficial) | Editar archivos `.mmd`, resaltado de sintaxis y exportar SVG/PNG |
| **Markdown All in One** | Atajos y comodidades extra para Markdown |

### Paso 5 · Laboratorio de pruebas: mermaid.live

La web [mermaid.live](https://mermaid.live) es el mejor banco de pruebas: pegas el código, ves el diagrama al instante y te muestra **mensajes de error mucho más claros** que el preview. También permite exportar SVG/PNG y compartir un enlace.

> Consejo: usa VS Code para escribir y mermaid.live cuando algo no renderice y quieras saber por qué.

---

## 5. Tu primer diagrama

```mermaid
flowchart TD
    A([Inicio]) --> B[Leer datos]
    B --> C{¿Datos válidos?}
    C -- Sí --> D[Procesar]
    C -- No --> E[Mostrar error]
    E --> B
    D --> F([Fin])
```

---

## 6. Anatomía de un diagrama

Todo diagrama Mermaid tiene dos partes:

```text
flowchart TD
└────┬───┘ └┬┘
     │      └── dirección (TD = top-down)
     └── tipo de diagrama
    A([Inicio]) --> B[Leer datos]
    └┬┘  └──┬──┘ └┬┘  └────┬────┘
     │      │     │        └── etiqueta visible
     │      │     └── conector
     │      └── forma (píldora)
     └── id del nodo
```

Conceptos que se repiten en **todos** los tipos de diagrama:

- **Tipo de diagrama**: `flowchart`, `classDiagram`, `sequenceDiagram`, `stateDiagram-v2`, `erDiagram`, `gantt`, `mindmap`, `gitGraph`…
- **Identificadores (ids)**: nombres internos (`A`, `B`, `Pedido`) que no se ven en el dibujo.
- **Etiquetas**: el texto visible entre corchetes o comillas.
- **Comentarios**: una línea que empieza por `%%` y no se dibuja.

```mermaid
flowchart LR
    %% Esto es un comentario: no aparece en el diagrama
    A[Paso 1] --> B[Paso 2]
```

- **Indentación**: en la mayoría de diagramas es cuestión de estilo, pero en `mindmap` es obligatoria y significativa (la jerarquía se define por sangría).
- **No hacen falta puntos y coma** al final de cada línea.

---

## 7. Cómo depurar un diagrama

Cuando un diagrama no se dibuja:

1. **Aísla**: copia solo el diagrama que falla a [mermaid.live](https://mermaid.live). A veces el problema es un carácter invisible o una comilla rara.
2. **Biseca**: comenta la mitad de las líneas con `%%` y comprueba si renderiza. Repite hasta dar con la línea culpable.
3. **Reduce**: sustituye etiquetas por texto simple (`A[prueba]`). Si así funciona, el problema está en el texto de una etiqueta.
4. **Consulta la tabla** de errores típicos de abajo.

> Regla mental: Mermaid casi siempre falla por **un carácter** (una comilla, un paréntesis, una flecha del diagrama equivocado), no por el diagrama entero.

---

## 8. Errores típicos

| # | Error | Ejemplo que falla | Solución |
|---|-------|-------------------|----------|
| 1 | Falta la palabra `mermaid` en el bloque | ```` ``` ```` + `flowchart TD` | ```` ```mermaid ```` |
| 2 | Paréntesis o corchetes dentro de una etiqueta | `A[Calcular (total)]` | `A["Calcular (total)"]` |
| 3 | Usar `end` en minúsculas como texto dentro de un `subgraph` | `A[end]` | `A[Fin]` o `A["end"]` |
| 4 | Mezclar sintaxis de diagramas distintos | `flowchart TD` con `A->>B` | Usa `-->` en flowchart |
| 5 | Comillas tipográficas | `A[“Hola”]` | `A["Hola"]` |
| 6 | Olvidar cerrar un `subgraph` | falta la línea `end` | Añade `end` |
| 7 | Reutilizar un id con otra forma | `A[Inicio]` y luego `A{Decisión}` | Un id = un nodo; usa ids distintos |
| 8 | Espacios mal puestos en etiquetas de flecha | `A --texto--> B` | `A -- texto --> B` o `A -->|texto| B` |

> Los acentos y signos como `¿`, `!` o `≤` suelen funcionar sin problema. El peligro está en **paréntesis, comillas y palabras reservadas**.

---

## 9. Ejercicios

### Ejercicio 1 · Primer diagrama

Crea un diagrama `flowchart` que muestre tres pasos en horizontal: **Abrir**, **Escribir**, **Guardar**.

<details>
<summary>Ver solución</summary>

```mermaid
flowchart LR
    A[Abrir] --> B[Escribir]
    B --> C[Guardar]
```

</details>

### Ejercicio 2 · Corrige el error

Este código no renderiza. ¿Por qué?

```text
flowchart TD
    A[Calcular (media)] --> B[Fin]
```

<details>
<summary>Ver solución</summary>

Los paréntesis dentro de la etiqueta se interpretan como parte de la sintaxis de la forma. Hay que entrecomillar el texto:

```mermaid
flowchart TD
    A["Calcular (media)"] --> B[Fin]
```

</details>

### Ejercicio 3 · Identifica lo que falta

```text
flowchart LR
    Inicio --> Fin
```

¿Renderiza así? ¿Qué le añadirías para que se vea mejor?

<details>
<summary>Ver solución</summary>

Sí renderiza: `Inicio` y `Fin` son ids válidos y se muestran como texto sin forma especial. Para que se vea mejor se les puede dar forma de píldora:

```mermaid
flowchart LR
    Inicio([Inicio]) --> Fin([Fin])
```

</details>

### Ejercicio 4 · Comentarios y dirección

Toma el diagrama del ejercicio 1, cámbialo a dirección `TD` y añade un comentario `%% pasos del editor`.

<details>
<summary>Ver solución</summary>

```mermaid
flowchart TD
    %% pasos del editor
    A[Abrir] --> B[Escribir]
    B --> C[Guardar]
```

</details>

### Ejercicio 5 · Encuentra la flecha imposible

¿Por qué falla esta línea en un `flowchart`?

```text
A -> B
```

<details>
<summary>Ver solución</summary>

`->` es sintaxis de otros diagramas (por ejemplo, algunos de secuencia). En `flowchart` las flechas son `-->`, `---`, `-.->`, `==>`…:

```mermaid
flowchart LR
    A --> B
```

</details>

---

## 10. Chuleta del bloque

| Necesito… | Escribo… |
|---|---|
| Abrir un bloque de diagrama | ```` ```mermaid ```` |
| Comentar una línea | `%% comentario` |
| Ver el preview | `Ctrl+Shift+V` |
| Ver el preview al lado | `Ctrl+K` `V` |
| Probar rápido / ver errores claros | [mermaid.live](https://mermaid.live) |
| Instalar soporte en VS Code | Extensión *Markdown Preview Mermaid Support* |
| Editar `.mmd` y exportar | Extensión *Mermaid Chart* |

> **Siguiente bloque:** [02 · Flowchart](02-flowchart.md) — donde de verdad empieza la programación.
