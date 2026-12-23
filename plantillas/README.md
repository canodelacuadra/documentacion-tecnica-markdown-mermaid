# Plantillas reutilizables

Esqueletos en formato `.mmd` (solo el código del diagrama, sin bloque Markdown) listos para copiar, renombrar y adaptar en clase.

| Archivo | Tipo de diagrama | Qué cambiar |
|---|---|---|
| `01-flowchart-algoritmo.mmd` | Flowchart | Pasos, condiciones y textos de entrada/salida |
| `02-uml-clases.mmd` | Clases UML | Clases, atributos, métodos y multiplicidades |
| `03-uml-secuencia.mmd` | Secuencia UML | Participantes, mensajes y ramas `alt` |
| `04-uml-estados.mmd` | Estados UML | Estados, eventos y transiciones |
| `05-entidad-relacion.mmd` | Entidad-Relación | Entidades, atributos, claves y cardinalidades |
| `06-gantt.mmd` | Gantt | Tareas, fechas, duraciones y secciones |
| `07-mindmap.mmd` | Mindmap | Ramas e ideas (¡respeta la sangría!) |
| `08-gitgraph.mmd` | GitGraph | Ramas, commits, merges y etiquetas |

## Cómo usarlas

1. **Copia** el archivo y renómbralo (por ejemplo `mi-proyecto.mmd`).
2. Ábrelo con la extensión **Mermaid Chart** de VS Code (preview y exportación a SVG/PNG), o pega su contenido en [mermaid.live](https://mermaid.live).
3. También puedes incrustarlo dentro de un `.md`:

````markdown
```mermaid
flowchart TD
    A[Inicio] --> B[Fin]
```
````

4. Sustituye los textos de ejemplo por los de tu caso real.
