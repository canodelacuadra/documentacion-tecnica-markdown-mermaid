# 09 · Chuleta rápida de Markdown

> Referencia compacta de la sintaxis Markdown. Pensada para imprimir y tener al lado mientras escribes apuntes, READMEs o documentación.

## Reglas de oro

- **Una línea en blanco** entre bloques (párrafo, lista, tabla, código…). Es el error nº 1.
- Los símbolos van **pegados al texto**: `# Título`, no `#Título`; `**texto**`, no `** texto **`.
- Markdown se lee bien en crudo: si se entiende sin renderizar, está bien escrito.
- GitHub, VS Code y GitLab admiten pequeñas variantes (GFM).

## Estructura

| Necesito… | Escribo… |
|---|---|
| Título H1 (uno por documento) | `# Título` |
| Título H2 | `## Sección` |
| H3–H6 | `###`, `####`, `#####`, `######` |
| Párrafo | texto separado por una línea en blanco |
| Salto de línea duro | dos espacios al final, o `<br/>` |
| Separador | `---` |
| Cita | `> texto` |
| Cita anidada | `> > texto` |

## Énfasis y código en línea

| Necesito… | Escribo… | Se ve |
|---|---|---|
| Negrita | `**texto**` | **texto** |
| Cursiva | `*texto*` | *texto* |
| Ambos | `***texto***` | ***texto*** |
| Tachado | `~~texto~~` | ~~texto~~ |
| Código | `` `código` `` | `código` |
| Escapar un símbolo | `\*` | \* |

## Listas

```markdown
- viñeta
- viñeta
  - anidada (dos espacios)

1. numerada
2. numerada

- [ ] tarea pendiente
- [x] tarea hecha
```

## Enlaces e imágenes

```markdown
[texto visible](https://ejemplo.com)
![texto alternativo](imagen.png)
[título con tooltip](https://ejemplo.com "título")
<https://ejemplo.com>              enlace automático
[ir a la sección](#mi-seccion)     ancla interna
```

## Tablas

```markdown
| Columna A | Columna B |
|-----------|-----------|
| dato      | dato      |
```

Alineación en la línea separadora:

| Escribo | Alineación |
|---|---|
| `:---` | izquierda |
| `:---:` | centrada |
| `---:` | derecha |

> Si el contenido lleva una barra vertical, escápala: `a \| b`.

## Código

Código en línea: `` `código` ``

Bloque con lenguaje (colorea la sintaxis):

````markdown
```js
console.log("hola");
```
````

> Para mostrar un bloque de código dentro de otro bloque, usa **cuatro** comillas invertidas por fuera.

## HTML útil

```markdown
<details>
<summary>Ver solución</summary>

Contenido oculto hasta hacer clic.

</details>

línea 1<br/>línea 2

<!-- comentario que no se muestra -->
```

GitHub permite un subconjunto: `details`, `summary`, `br`, comentarios…

## Extensiones GFM (GitHub)

- Tablas, tachado, checklists y enlaces automáticos.

Notas al pie:

```markdown
Una nota al pie[^1].

[^1]: El texto de la nota.
```

Alertas:

```markdown
> [!NOTE]
> Información útil.
```

| Alerta | Uso |
|---|---|
| `[!NOTE]` | información |
| `[!TIP]` | consejo |
| `[!IMPORTANT]` | clave |
| `[!WARNING]` | cuidado |
| `[!CAUTION]` | riesgo grave |

## Markdown en VS Code

| Acción | Cómo |
|---|---|
| Preview | `Ctrl+Shift+V` |
| Preview al lado | `Ctrl+K` `V` |
| Extensión recomendada | Markdown All in One |
| Detectar errores | markdownlint |
| Exportar a PDF | Markdown PDF |
| Exportar a Word | `pandoc -s archivo.md -o archivo.docx` |

## Los errores que más rompen

| Error | Arreglo |
|---|---|
| Tabla sin línea separadora | añadir `\|---\|---\|` |
| Bloque de código sin cerrar | añadir la línea de cierre del bloque |
| Lista pegada al párrafo anterior | línea en blanco antes |
| Espacios antes de `#` | quitar la sangría |
| Barra vertical sin escapar en una tabla | escribir `\|` |
| URL con espacios | codificar el espacio como `%20` |
| Comillas tipográficas en código | usar comillas rectas `" "` |
