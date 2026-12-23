# 08 · Chuleta rápida de Mermaid

> Referencia compacta de todos los tipos vistos. Pensada para imprimir y tener al lado mientras trabajas.

## Atajos y entorno

| Acción | Cómo |
|---|---|
| Preview en VS Code | `Ctrl+Shift+V` |
| Preview al lado | `Ctrl+K` y luego `V` |
| Laboratorio online | [mermaid.live](https://mermaid.live) |
| Extensión de soporte | *Markdown Preview Mermaid Support* (Matt Bierner) |
| Editar `.mmd` y exportar | Extensión *Mermaid Chart* |
| Exportar a PDF para imprimir | Extensión *Markdown PDF* (`Markdown PDF: Export (pdf)`) |

## Reglas generales

````text
```mermaid      ← el bloque empieza con la palabra mermaid
flowchart TD    ← tipo de diagrama en la primera línea
A --> B         ← una sentencia por línea
%% comentario   ← líneas que empiezan por %% no se dibujan
```
````

---

## Flowchart

```text
flowchart TD                  dirección: TD | TB | BT | LR | RL
A[Proceso]                    rectángulo
A([Inicio])                   píldora (inicio/fin)
A{¿Decisión?}                 rombo
A[/Entrada y salida/]         paralelogramo
A[(Base de datos)]            cilindro
A[[Subrutina]]                subrutina
A((Conector))                 círculo
A --> B                       flecha
A --- B                       línea
A -.-> B                      discontinua
A ==> B                       gruesa
A -->|sí| B                   flecha etiquetada
A -- texto --> B              alternativa con espacios
subgraph Id [Título]          agrupar
  ...
end
classDef c fill:#eee,stroke:#333
A[Texto]:::c                  aplicar estilo
```

---

## UML · Clases

```text
classDiagram
class Nombre {
  -String atributo
  +metodo(args) void
}
Base <|-- Hija                herencia (triángulo → base)
Todo *-- Parte                composición
Todo o-- Parte                agregación
A --> B : verbo               asociación
A ..> B                       dependencia
Interfaz <|.. Clase           realización
A "1" --> "0..*" B : verbo    multiplicidad
note for A "texto"
```

Visibilidad: `+` pública · `-` privada · `#` protegida · `~` paquete.

---

## UML · Secuencia

```text
sequenceDiagram
actor U as Usuario
participant S as Servidor
U->>S: petición              flecha sólida
S-->>U: respuesta            discontinua (respuesta)
U->>+S: activa
S-->>-U: desactiva
Note over U,S: texto
alt condición
  ...
else otra
  ...
end
opt condición / loop texto / par texto … and … / break / critical
autonumber                   numera los mensajes
```

---

## UML · Estados

```text
stateDiagram-v2
[*] --> Inicio               estado inicial
Inicio --> Proceso : evento
Proceso --> [*]              estado final
state "En revisión" as Rev   alias con espacios
state X {                    estado compuesto
  [*] --> Y
}
state S {                    concurrencia: regiones con --
  [*] --> A
  --
  [*] --> B
}
state d <<choice>>           decisión
direction LR
note right of X : texto
```

---

## Entidad-Relación

```text
erDiagram
A ||--o{ B : verbo
ENTIDAD {
  int id PK
  int otra FK
  string email UK "único"
}
```

| Símbolo | Izquierda | Derecha | Significado |
|---|---|---|---|
| uno exacto | `\|\|` | `\|\|` | exactamente 1 |
| cero o uno | `\|o` | `o\|` | 0..1 |
| uno o más | `}\|` | `\|{` | 1..N |
| cero o más | `}o` | `o{` | 0..N |

Línea `--` identificadora; `..` no identificadora.

---

## Gantt

```text
gantt
title Mi plan
dateFormat YYYY-MM-DD
axisFormat %d/%m
excludes weekends
section Fase
Tarea      :done, a1, 2026-01-07, 5d
Otra       :active, a2, after a1, 3d
Crítica    :crit, a3, after a2, 2d
Hito       :milestone, m1, after a3, 0d
```

Formato de tarea: `Nombre : etiquetas, id, inicio, duración`.

---

## Mindmap

```text
mindmap
  root((Raíz))
    Rama
      Hoja
```

- La jerarquía es **la sangría** (no flechas).
- Formas: `((círculo))`, `(redondeado)`, `[cuadrado]`, `{{hexágono}}`, `))estallido((`, `)nube(`.

---

## GitGraph

```text
gitGraph
commit id: "inicial"
branch develop
checkout develop
commit id: "feature"
branch fix
checkout fix
commit id: "hotfix"
checkout develop
merge fix
checkout main
merge develop tag: "v1.0"
```

| Comando | Efecto |
|---|---|
| `commit` | Commit en la rama actual |
| `branch x` | Crea la rama `x` |
| `checkout x` | Se mueve a la rama `x` |
| `merge x` | Fusiona `x` en la rama actual |
| `merge x tag: "v1"` | Fusiona y etiqueta |

---

## Los 10 errores que más rompen

| Error | Arreglo |
|---|---|
| Falta `mermaid` en el bloque | ```` ```mermaid ```` |
| Paréntesis dentro de `[ ]` | Entrecomillar: `A["Calcular (IVA)"]` |
| `end` en minúsculas como etiqueta | `A[Fin]` o `A["end"]` |
| Mezclar flechas de diagramas distintos | Flowchart: `-->` · Secuencia: `->>` / `-->>` |
| Fragmento sin cerrar | Añadir `end` |
| Subgrafo sin `end` | Añadir `end` |
| Comillas tipográficas `“ ”` | Comillas rectas `" "` |
| Participante/estado con espacios | Alias: `participant CW as Cliente Web` |
| Reutilizar un id con otra forma | Ids distintos para nodos distintos |
| Indentación inconsistente en mindmap | Mismos espacios en todo el archivo |

## Depurar en 4 pasos

1. Copia el diagrama a [mermaid.live](https://mermaid.live) (mejores mensajes de error).
2. Comenta la mitad de las líneas con `%%` y prueba.
3. Reduce las etiquetas a texto simple.
4. Consulta la tabla de errores de arriba.
