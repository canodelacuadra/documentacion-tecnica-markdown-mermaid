# Documentación técnica en el desarrollo del software: Markdown y Mermaid

Apuntes de **documentación técnica** con **Markdown** y **Mermaid** en **VS Code**, para el módulo 2 (*proceso de desarrollo del software y programación*) del certificado de profesionalidad **IFCD0210 – Desarrollo de aplicaciones con tecnologías web**.

Cada documento es autónomo y sigue siempre la misma estructura:

> **teoría breve → ejemplo → «cópialo tú» → ejercicios con soluciones plegables → errores típicos → chuleta del bloque**

La idea: que aprendas a tu ritmo y que puedas reutilizar cada archivo tal cual en tus clases.

---

## Índice

| # | Documento | Contenido |
|---|-----------|-----------|
| 0 | [Documentación y Markdown](00-documentacion-y-markdown.md) | Qué es la documentación técnica, su papel en el ciclo de vida y sintaxis de Markdown |
| 1 | [Fundamentos Mermaid](01-fundamentos-mermaid.md) | Qué es Mermaid, configuración de VS Code, primer diagrama y errores de sintaxis |
| 2 | [Flowchart](02-flowchart.md) | Formas, flechas, decisiones, bucles y subgrafos (la base de la programación) |
| 3 | [UML · Clases](03-uml-clases.md) | Clases, atributos, métodos, herencia, composición y agregación |
| 4 | [UML · Secuencia](04-uml-secuencia.md) | Mensajes entre componentes en el tiempo |
| 5 | [UML · Estados](05-uml-estados.md) | Ciclos de vida, transiciones y estados compuestos |
| 6 | [Entidad-Relación](06-entidad-relacion.md) | Entidades, atributos y cardinalidades (modelado de datos) |
| 7 | [Gestión de proyecto](07-gestion-proyecto.md) | Gantt, mindmap y gitGraph |
| 8 | [Chuleta Mermaid](08-chuleta-mermaid.md) | Referencia rápida de todos los tipos de Mermaid (pensada para imprimir) |
| 9 | [Chuleta Markdown](09-chuleta-markdown.md) | Referencia rápida de sintaxis Markdown (pensada para imprimir) |
|   | [Plantillas](plantillas/) | Archivos `.mmd` listos para reutilizar en clase |

---

## Empezar en 3 pasos

1. Abre esta carpeta en **VS Code** (`Archivo → Abrir carpeta`).
2. Abre `01-fundamentos-mermaid.md` (o `00-documentacion-y-markdown.md` si antes quieres repasar Markdown).
3. Pulsa **`Ctrl+Shift+V`** para ver el documento renderizado junto al código.

No hace falta instalar Mermaid: los diagramas se dibujan en la vista previa de Markdown.

---

## Cómo reutilizar los apuntes en clase

- **Proyecta el preview** del Markdown: los diagramas se ven tal cual se escriben.
- Las soluciones están dentro de bloques `<details>`: **aparecen plegadas** y solo se despliegan al hacer clic (ideal para no dar la respuesta antes de tiempo).
- Los archivos de [`plantillas/`](plantillas/) son esqueletos `.mmd` que puedes copiar y repartir a los alumnos.
- Los ejercicios siguen tres formatos: **completar huecos**, **corregir errores** y **crear desde cero**.
- Si quieres que los alumnos prueben sin instalar nada: [mermaid.live](https://mermaid.live).

---

## Ejemplo completo en el ciclo de vida

En el repositorio de la app [Casa Rural El Olivo (UF1844)](https://github.com/canodelacuadra/uf1844-app) tienes un ejemplo real de estos apuntes aplicados a un proyecto: la carpeta [`uf1844-app/docs/`](https://github.com/canodelacuadra/uf1844-app/tree/main/uf1844-app/docs) documenta la app con Markdown y Mermaid fase por fase.

| Fase | Documento |
|---|---|
| Índice y mapa del ciclo de vida | [docs/README.md](https://github.com/canodelacuadra/uf1844-app/blob/main/uf1844-app/docs/README.md) |
| Planificación | [01-planificacion.md](https://github.com/canodelacuadra/uf1844-app/blob/main/uf1844-app/docs/01-planificacion.md) |
| Requisitos | [02-requisitos.md](https://github.com/canodelacuadra/uf1844-app/blob/main/uf1844-app/docs/02-requisitos.md) |
| Análisis | [03-analisis.md](https://github.com/canodelacuadra/uf1844-app/blob/main/uf1844-app/docs/03-analisis.md) |
| Diseño | [04-diseno.md](https://github.com/canodelacuadra/uf1844-app/blob/main/uf1844-app/docs/04-diseno.md) |
| Implementación | [05-implementacion.md](https://github.com/canodelacuadra/uf1844-app/blob/main/uf1844-app/docs/05-implementacion.md) |
| Pruebas | [06-pruebas.md](https://github.com/canodelacuadra/uf1844-app/blob/main/uf1844-app/docs/06-pruebas.md) |
| Despliegue y mantenimiento | [07-despliegue-mantenimiento.md](https://github.com/canodelacuadra/uf1844-app/blob/main/uf1844-app/docs/07-despliegue-mantenimiento.md) |

---

## Requisitos

- **VS Code** (versión reciente; ya renderiza Mermaid en el preview de Markdown).
- Si tu versión no lo renderiza: extensión **Markdown Preview Mermaid Support** (Matt Bierner).
- Opcional: extensión **Mermaid Chart** para editar archivos `.mmd` y exportar SVG/PNG.
- Mermaid también se renderiza de forma nativa en GitHub, GitLab y Notion.

---

## Licencia

Este material se distribuye bajo la licencia **Creative Commons Atribución 4.0 Internacional (CC BY 4.0)**: puedes usarlo, compartirlo y adaptarlo citando la autoría. Consulta el archivo [LICENSE](LICENSE) para los detalles.
