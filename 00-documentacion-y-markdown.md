# 00 · Documentación técnica y Markdown

> **Objetivo del bloque:** entender por qué documentar es parte del proceso de desarrollo y dominar Markdown, el formato en el que se escriben estos apuntes y todos sus diagramas.

## Índice del bloque

1. [¿Qué es la documentación técnica?](#1-qué-es-la-documentación-técnica)
2. [Para quién se documenta](#2-para-quién-se-documenta)
3. [La documentación en el ciclo de vida](#3-la-documentación-en-el-ciclo-de-vida)
4. [Tipos de documentación](#4-tipos-de-documentación)
5. [Buenas prácticas](#5-buenas-prácticas)
6. [Markdown: el formato](#6-markdown-el-formato)
7. [Sintaxis esencial](#7-sintaxis-esencial)
8. [Elementos avanzados útiles](#8-elementos-avanzados-útiles)
9. [Markdown en VS Code](#9-markdown-en-vs-code)
10. [Errores típicos](#10-errores-típicos)
11. [Ejercicios](#11-ejercicios)
12. [Chuleta del bloque](#12-chuleta-del-bloque)

---

## 1. ¿Qué es la documentación técnica?

Es el conjunto de textos que explican **qué es** un sistema, **cómo se usa**, **cómo se mantiene** y **por qué** se tomaron ciertas decisiones. No es un trámite: es parte del producto.

Ejemplos que ya usas sin darte cuenta:

- El **README** de un repositorio de GitHub.
- La documentación de **MDN** cuando consultas cómo se usa una función de JavaScript.
- El **manual** de tu móvil.
- Los **comentarios** de un programa.
- Los **diagramas** de arquitectura de un proyecto.

> La documentación no es lo que se escribe cuando sobra tiempo: es lo que permite que otras personas (y tú mismo dentro de seis meses) puedan seguir trabajando.

---

## 2. Para quién se documenta

| Audiencia | Qué necesita saber | Dónde lo encuentra |
|---|---|---|
| Compañeros de equipo | Cómo está montado el proyecto y cómo contribuir | README, CONTRIBUTING, issues |
| Futuros mantenedores (tú incluido) | Por qué se tomó cada decisión | ADR, changelog, comentarios |
| Usuarios finales | Cómo usar el programa | Manual, tutorial, FAQ |
| Clientes o docentes | Qué se ha construido y cómo se ha validado | Memoria, informe, pruebas |
| Otros sistemas | Cómo integrarse con el software | Documentación de API |

> **Regla de oro:** escribe para el lector, no para ti. Si enseñas a alumnos, no asumas tu contexto: asume el suyo.

---

## 3. La documentación en el ciclo de vida

La documentación se genera en **todas** las fases y se actualiza con el proyecto:

| Fase | Qué se documenta | Ejemplo |
|---|---|---|
| Requisitos | Especificación, casos de uso | [Flowchart](02-flowchart.md), [mindmap](07-gestion-proyecto.md) |
| Análisis | Modelo del sistema, procesos | [Diagramas de secuencia](04-uml-secuencia.md) |
| Diseño | Arquitectura, clases, modelo de datos | [Clases](03-uml-clases.md), [ER](06-entidad-relacion.md) |
| Implementación | README, API, comentarios, algoritmos | [Flowchart](02-flowchart.md) |
| Pruebas | Plan de pruebas, casos, resultados | [Secuencia](04-uml-secuencia.md), [estados](05-uml-estados.md) |
| Despliegue | Manual de instalación y configuración | README, guía de despliegue |
| Mantenimiento | Changelog, incidencias, decisiones | CHANGELOG, issues, ADR |

Los diagramas que verás en el resto de esta colección **son documentación**: Mermaid es una forma de escribirla mantenible.

> **Ejemplo completo:** puedes ver este ciclo aplicado a una app real, con sus diagramas y enlaces al código, en la carpeta [`uf1844-app/docs/`](https://github.com/canodelacuadra/uf1844-app/tree/main/uf1844-app/docs) del repositorio [Casa Rural El Olivo](https://github.com/canodelacuadra/uf1844-app).

---

## 4. Tipos de documentación

### De producto

Describe el software en sí:

- **Requisitos**: qué debe hacer.
- **Diseño y arquitectura**: cómo está construido.
- **API**: cómo se comunica con otros programas.
- **Manual de usuario** y **tutoriales**: cómo se usa.

### De proyecto

Describe el trabajo alrededor del software:

- **README**: la puerta de entrada al repositorio.
- **CHANGELOG**: qué cambió en cada versión.
- **Issues y pull requests**: tareas, errores y revisiones.
- **ADR** (*Architecture Decision Record*): por qué se eligió una solución.
- **Actas y memorias**: seguimiento del trabajo.

---

## 5. Buenas prácticas

- **Piensa en la audiencia** antes de escribir la primera línea.
- **Empieza por el objetivo**: ¿qué problema resuelve este documento?
- **Ejemplos antes que adjetivos**: un bloque de código vale más que un párrafo abstracto.
- **Mantén visibles el estado y la fecha**: un documento desactualizado es peor que ninguno.
- **Estructura con títulos, listas y tablas**: facilita el escaneo rápido.
- **Incluye diagramas** cuando expliquen mejor que el texto.
- **Versiona con Git**: la documentación también es código.
- **Sé breve y concreto**: mejor un README corto y útil que uno largo y vacío.

Checklist rápida antes de publicar un documento:

- [ ] ¿Se entiende sin contexto previo?
- [ ] ¿Tiene un ejemplo funcional?
- [ ] ¿Los enlaces funcionan?
- [ ] ¿Está actualizado con el código?

---

## 6. Markdown: el formato

**Markdown** es un lenguaje de marcado ligero: texto normal con unos pocos símbolos para dar formato. Su gracia es que **se puede leer sin renderizar** y se convierte a HTML cuando hace falta.

| Ventaja | Por qué importa |
|---|---|
| Legible en crudo | Sin instalar nada se entiende el documento |
| Texto plano | Se versiona con Git y se compara con `diff` |
| Multiplataforma | GitHub, GitLab, Notion, VS Code, ChatGPT… |
| Base de Mermaid | Los diagramas se escriben en bloques de código Markdown |

- Extensión: `.md`
- Archivo típico: `README.md`

---

## 7. Sintaxis esencial

### Títulos

```markdown
# Título de nivel 1
## Título de nivel 2
### Título de nivel 3
```

- Deja **una línea en blanco** antes y después.
- Normalmente solo hay **un `#`** por documento (el título).

### Énfasis y código en línea

| Escribes | Obtienes |
|---|---|
| `**texto**` | **texto** |
| `*texto*` | *texto* |
| `~~texto~~` | ~~texto~~ |
| `` `código` `` | `código` |

### Listas

```markdown
- elemento
- elemento
  - subelemento

1. primero
2. segundo
```

> Deja una línea en blanco antes de la lista para que no se mezcle con el párrafo anterior.

### Enlaces e imágenes

```markdown
[texto del enlace](https://ejemplo.com)
![texto alternativo](imagen.png)
```

### Tablas

```markdown
| Comando | Qué hace |
|---------|----------|
| crear   | añade una tarea |
| listar  | muestra las tareas |
```

La segunda línea (`|---|---|`) es obligatoria: marca la separación entre cabecera y filas.

### Bloques de código

````markdown
```js
console.log("hola");
```
````

Con el lenguaje indicado se colorea el código. Y si el lenguaje es `mermaid`… se dibuja un diagrama:

```mermaid
flowchart LR
    A[Texto en Markdown] --> B[Mermaid lo dibuja]
```

### Citas y separadores

```markdown
> Esto es una cita

---
```

---

## 8. Elementos avanzados útiles

### Soluciones plegables

Perfectas para ejercicios en clase: el contenido queda oculto hasta que se hace clic.

```markdown
<details>
<summary>Ver solución</summary>

Aquí va la solución.

</details>
```

<details>
<summary>Ver ejemplo funcionando</summary>

Esta es la solución: `2 + 2 = 4`.

</details>

### Checklists

```markdown
- [x] tarea hecha
- [ ] tarea pendiente
```

- [x] tarea hecha
- [ ] tarea pendiente

### Comentarios

`<!-- esto no se muestra -->` → sirve para notas internas del editor.

### Escapar caracteres

Si quieres mostrar un símbolo especial tal cual, pon una barra invertida delante: `\*` muestra \*, y `` \` `` muestra \`.

---

## 9. Markdown en VS Code

| Acción | Atajo |
|---|---|
| Preview completo | `Ctrl+Shift+V` |
| Preview al lado | `Ctrl+K` y luego `V` |

Extensiones útiles:

| Extensión | Para qué |
|---|---|
| **Markdown All in One** | Atajos, índice automático, listas |
| **markdownlint** | Detecta errores de formato |
| **Markdown PDF** | Exporta a PDF para imprimir o repartir |
| **Markdown Preview Mermaid Support** | Dibuja los bloques `mermaid` |

Y recuerda: GitHub renderiza Markdown (con tablas y Mermaid) sin instalar nada.

---

## 10. Errores típicos

| # | Error | Ejemplo que falla | Solución |
|---|-------|-------------------|----------|
| 1 | Tabla sin línea separadora | `\| A \| B \|` + filas directamente | Añadir `\|---\|---\|` |
| 2 | Bloque de código sin cerrar | ```` ```js ```` sin cierre | Cerrar con ```` ``` ```` |
| 3 | Lista pegada al párrafo | texto y al día siguiente `- item` | Línea en blanco antes |
| 4 | Título con espacios delante | `    # Título` | Sin sangría: `# Título` |
| 5 | Enlace con espacios en la URL | `[doc](https://x.com/mi página)` | `https://x.com/mi%20p%C3%A1gina` o `<https://x.com/mi página>` |
| 6 | Barra `\|` dentro de una tabla | `\| `a \| b` \|` | Escapar: `a \| b` |
| 7 | Comillas tipográficas en código | `“hola”` | `"hola"` |
| 8 | HTML que GitHub no permite | etiquetas raras | Usa solo `<details>`, `<summary>`, `<br/>`… |

---

## 11. Ejercicios

### Ejercicio 1 · README mínimo

Escribe el README de un proyecto llamado **Gestor de tareas** que tenga:

- Título y descripción breve.
- Sección de instalación con un bloque de código (`npm install tareas`).
- Sección de uso con una lista de comandos.
- Autor y licencia.

<details>
<summary>Ver solución (una de muchas)</summary>

````markdown
# Gestor de tareas

Una utilidad de línea de comandos para organizar tus tareas diarias.

## Instalación

```bash
npm install tareas
```

## Uso

- `tareas crear "Comprar pan"` → crea una tarea.
- `tareas listar` → muestra las tareas pendientes.
- `tareas borrar 3` → borra la tarea número 3.

## Autor

José · Licencia MIT
````

</details>

### Ejercicio 2 · Corrige el Markdown roto

Este documento no se ve como debería. Encuentra los tres errores:

````text
# Mi proyecto

## Comandos

| Comando | Qué hace |
| crear | añade una tarea |
| listar | muestra las tareas |

## Ejemplo

```js
crear("Comprar pan")

## Más info

Visita [la documentación](https://example.com/mi página).
````

<details>
<summary>Ver solución</summary>

1. La tabla no tiene línea separadora → falta `|---|---|`.
2. El bloque de código nunca se cierra → falta la línea ``` después de `crear(...)`.
3. El enlace contiene un espacio en la URL → codificarlo como `%20`.

Versión corregida:

````markdown
# Mi proyecto

## Comandos

| Comando | Qué hace |
|---|---|
| crear | añade una tarea |
| listar | muestra las tareas |

## Ejemplo

```js
crear("Comprar pan")
```

## Más info

Visita [la documentación](https://example.com/mi%20p%C3%A1gina).
````

</details>

### Ejercicio 3 · Tabla de notas

Crea una tabla con las columnas `Alumno`, `Nota` y `Estado`, y tres filas. Marca en negrita las notas aprobadas.

<details>
<summary>Ver solución</summary>

```markdown
| Alumno | Nota | Estado |
|--------|------|--------|
| Ana    | **8** | Aprobada |
| Luis   | 4    | Suspenso |
| Marta  | **6** | Aprobada |
```

Se ve así:

| Alumno | Nota | Estado |
|--------|------|--------|
| Ana    | **8** | Aprobada |
| Luis   | 4    | Suspenso |
| Marta  | **6** | Aprobada |

</details>

### Ejercicio 4 · Solución plegable

Escribe un ejercicio corto (por ejemplo, «¿cuánto es 7 × 8?») y su solución dentro de un bloque `<details>` con `<summary>Ver solución</summary>`.

<details>
<summary>Ver solución</summary>

```markdown
¿Cuánto es 7 × 8?

<details>
<summary>Ver solución</summary>

56

</details>
```

</details>

### Ejercicio 5 · Reto: el README de esta colección

Escribe, en un archivo nuevo, un README para esta colección de apuntes que incluya: título, descripción, índice con enlaces a los documentos, requisitos y cómo empezar.

<details>
<summary>Ver pista y rúbrica</summary>

Rúbrica orientativa:

- [ ] Título y descripción clara (2 pts)
- [ ] Índice con enlaces relativos correctos (3 pts)
- [ ] Requisitos (1 pt)
- [ ] Cómo empezar en pasos (2 pts)
- [ ] Formato Markdown correcto: tablas, listas y bloques (2 pts)

Puedes comparar tu resultado con el [README](README.md) real de la colección.

</details>

---

## 12. Chuleta del bloque

| Necesito… | Escribo… |
|---|---|
| Título | `# Título` (y `##`, `###`…) |
| Negrita / cursiva | `**texto**` / `*texto*` |
| Código en línea | `` `código` `` |
| Lista | `- elemento` |
| Lista numerada | `1. elemento` |
| Enlace | `[texto](url)` |
| Imagen | `![alt](ruta)` |
| Tabla | `\| A \| B \|` + `\|---\|---\|` |
| Bloque de código | triple comilla invertida + lenguaje |
| Diagrama Mermaid | bloque de código con lenguaje `mermaid` |
| Cita | `> texto` |
| Separador | `---` |
| Solución plegable | `<details><summary>…</summary>` |
| Checklist | `- [ ]` / `- [x]` |
| Comentario | `<!-- texto -->` |
| Preview en VS Code | `Ctrl+Shift+V` |
