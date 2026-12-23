# 02 · Flowchart (diagramas de flujo)

> **Objetivo del bloque:** dominar el diagrama más usado en programación: secuencias, decisiones y bucles. Es la base de todo lo demás.

## Índice del bloque

1. [Anatomía](#1-anatomía)
2. [Dirección del diagrama](#2-dirección-del-diagrama)
3. [Nodos y formas](#3-nodos-y-formas)
4. [Conexiones](#4-conexiones)
5. [Decisiones (if / else)](#5-decisiones-if--else)
6. [Bucles (while / for)](#6-bucles-while--for)
7. [Subgrafos](#7-subgrafos)
8. [Estilos](#8-estilos)
9. [Ejemplos completos](#9-ejemplos-completos)
10. [Errores típicos](#10-errores-típicos)
11. [Ejercicios](#11-ejercicios)
12. [Chuleta del bloque](#12-chuleta-del-bloque)

---

## 1. Anatomía

```mermaid
flowchart TD
    A[Inicio] --> B[Fin]
```

| Parte | Ejemplo | Significado |
|---|---|---|
| Tipo | `flowchart` | Tipo de diagrama |
| Dirección | `TD` | Del inglés *top-down* (de arriba abajo) |
| Id del nodo | `A` | Nombre interno (no se ve) |
| Forma + etiqueta | `[Inicio]` | Rectángulo con el texto «Inicio» |
| Conector | `-->` | Flecha de A a B |

> `graph` es el nombre antiguo del mismo tipo de diagrama. `flowchart` es el moderno y admite más formas: usa `flowchart`.

---

## 2. Dirección del diagrama

La dirección se escribe justo después de `flowchart`:

| Código | Significado |
|---|---|
| `TD` o `TB` | Arriba → abajo (*top-down / top-bottom*) |
| `BT` | Abajo → arriba |
| `LR` | Izquierda → derecha |
| `RL` | Derecha → izquierda |

El mismo diagrama cambia por completo según la dirección:

```mermaid
flowchart LR
    A[Pedido] --> B[Validar]
    B --> C[Cobrar]
    C --> D[Enviar]
```

> Consejo: `TD` va bien para algoritmos (se lee como un texto); `LR` va bien para procesos con muchos pasos en cadena.

---

## 3. Nodos y formas

Cada id de nodo puede tener una forma distinta. Las más útiles:

```mermaid
flowchart LR
    A([Inicio o fin]) --> B[Proceso]
    B --> C{Decisión}
    C --> D[/Entrada y salida/]
    D --> E[(Base de datos)]
    E --> F[[Subrutina]]
    F --> G((Conector))
```

| Forma | Sintaxis | Cuándo usarla |
|---|---|---|
| Rectángulo | `A[Proceso]` | Acción o paso |
| Rectángulo redondeado | `A(Proceso)` | Paso suave (alternativa) |
| Píldora | `A([Inicio])` | Inicio y fin |
| Rombo | `A{¿Decisión?}` | Condición con dos o más salidas |
| Círculo | `A((Conector))` | Enlace entre partes o evento |
| Subrutina | `A[[Función]]` | Llamada a una función |
| Cilindro | `A[(Base de datos)]` | Datos o almacenamiento |
| Paralelogramo | `A[/Entrada/]` | Entrada / salida |
| Hexágono | `A{{Preparar}}` | Preparación o paso especial |

> Un mismo id conserva **una sola forma** en todo el diagrama: `A[Inicio]` y luego `A{Fin}` se pisan. Usa ids distintos.

---

## 4. Conexiones

| Código | Resultado |
|---|---|
| `A --> B` | Flecha normal |
| `A --- B` | Línea sin flecha |
| `A -.-> B` | Flecha discontinua |
| `A ==> B` | Flecha gruesa (destacar el camino principal) |
| `A <--> B` | Doble flecha |
| `A --o B` | Termina en círculo |
| `A --x B` | Termina en aspa |
| `A -->|texto| B` | Flecha con etiqueta |
| `A -- texto --> B` | Flecha con etiqueta (alternativa) |
| `A -. texto .-> B` | Discontinua con etiqueta |

Además puedes **encadenar**: `A --> B --> C` equivale a dos flechas seguidas.

```mermaid
flowchart LR
    Validar -->|correcto| Guardar
    Validar -.->|revisar| Log
    Validar ==>|urgente| Alertar
    Validar -- cancelar --> Salir
```

> Las etiquetas con `|texto|` son las más robustas cuando el texto lleva acentos o espacios.

---

## 5. Decisiones (if / else)

Un rombo `{ }` tiene varias salidas; cada salida es una rama:

```mermaid
flowchart TD
    Inicio([Inicio]) --> Pedir[Pedir usuario y contraseña]
    Pedir --> Validar{¿Credenciales correctas?}
    Validar -- Sí --> Panel[Mostrar panel principal]
    Validar -- No --> Error[Mostrar mensaje de error]
    Error --> Intentos{¿Menos de 3 intentos?}
    Intentos -- Sí --> Pedir
    Intentos -- No --> Bloquear[Bloquear la cuenta]
    Panel --> Fin([Fin])
    Bloquear --> Fin
```

Así se traduce el código:

```text
if (credenciales correctas) { mostrar panel }
else if (intentos < 3)     { volver a pedir }
else                      { bloquear cuenta }
```

### Cópialo tú

Convierte este `if` en un diagrama:

```text
if (edad >= 18) { permitir } else { denegar }
```

<details>
<summary>Ver solución</summary>

```mermaid
flowchart TD
    Inicio([Inicio]) --> Edad[/Leer edad/]
    Edad --> Cond{¿edad ≥ 18?}
    Cond -- Sí --> Permitir[Permitir]
    Cond -- No --> Denegar[Denegar]
    Permitir --> Fin([Fin])
    Denegar --> Fin
```

</details>

---

## 6. Bucles (while / for)

Un bucle es una **flecha que vuelve hacia arriba**. Esa flecha de retorno es la que distingue un bucle de una secuencia normal.

### Bucle while: cuenta atrás

```mermaid
flowchart TD
    Inicio([Inicio]) --> Init[n = 10]
    Init --> Cond{¿n > 0?}
    Cond -- Sí --> Mostrar[/Mostrar n/]
    Mostrar --> Restar[n = n - 1]
    Restar --> Cond
    Cond -- No --> Fin([Fin])
```

### Bucle for: sumar del 1 al N

```mermaid
flowchart TD
    Inicio([Inicio]) --> Leer[/Leer N/]
    Leer --> Init[suma = 0, i = 1]
    Init --> Cond{¿i ≤ N?}
    Cond -- Sí --> Sumar[suma = suma + i]
    Sumar --> Inc[i = i + 1]
    Inc --> Cond
    Cond -- No --> Resultado[/Mostrar suma/]
    Resultado --> Fin([Fin])
```

> Los bucles siempre tienen la misma estructura: **inicializar → condición → cuerpo → actualizar → repetir condición**.

---

## 7. Subgrafos

Un `subgraph` agrupa nodos en una caja con título. Sirve para separar responsabilidades (frontend / backend, módulos, actores…):

```mermaid
flowchart LR
    subgraph Cliente [Navegador]
        Form[Formulario] --> JS[Validación JS]
    end
    subgraph Servidor [Backend]
        API[API REST] --> BD[(Base de datos)]
    end
    JS -->|fetch POST| API
    API -->|respuesta JSON| JS
```

Reglas:

- Se abre con `subgraph id [Título]` y **se cierra con `end`**.
- La palabra `end` no puede usarse como etiqueta de nodo dentro del subgrafo (rompe el parser).
- Se puede anidar un subgrafo dentro de otro.
- La dirección interna (`direction LR` dentro del subgrafo) puede ignorarse si hay flechas que cruzan la frontera del subgrafo.

---

## 8. Estilos

Para resaltar el camino principal o los nodos importantes:

```mermaid
flowchart TD
    A[Paso normal]:::normal --> B{¿Decisión?}:::decision
    B -- Sí --> C[Paso final]:::normal
    classDef normal fill:#E3F2FD,stroke:#1565C0,color:#0D47A1
    classDef decision fill:#FFF3E0,stroke:#EF6C00,color:#E65100
```

| Técnica | Sintaxis |
|---|---|
| Aplicar en línea | `A[Texto]:::nombreClase` |
| Definir clase | `classDef nombreClase fill:#color,stroke:#color` |
| Aplicar a varios ids | `class A,B nombreClase` |
| Estilo directo a un nodo | `style A fill:#f9f,stroke:#333` |
| Estilo a una flecha (por orden) | `linkStyle 0 stroke:#f00` |

> Los colores admiten hexadecimal (`#E3F2FD`) o nombres (`red`). Para una clase, lo justo es dos o tres colores bien elegidos.

---

## 9. Ejemplos completos

### Ejemplo A · Calcular el promedio de tres notas

```mermaid
flowchart TD
    Inicio([Inicio]) --> Leer[/Leer n1, n2, n3/]
    Leer --> Calc["promedio = (n1 + n2 + n3) / 3"]
    Calc --> Cond{¿promedio ≥ 5?}
    Cond -- Sí --> Aprobado[Mostrar APROBADO]
    Cond -- No --> Suspenso[Mostrar SUSPENDIDO]
    Aprobado --> Fin([Fin])
    Suspenso --> Fin
```

> Fíjate en `Calc["..."]`: lleva **paréntesis**, por eso está entre comillas.

### Ejemplo B · Menú de opciones

```mermaid
flowchart TD
    Inicio([Inicio]) --> Menu[Mostrar menú]
    Menu --> Opcion{Opción elegida}
    Opcion -- 1 --> Alta[Dar de alta]
    Opcion -- 2 --> Baja[Dar de baja]
    Opcion -- 3 --> Listar[Listar registros]
    Opcion -- 0 --> Salir([Salir])
    Alta --> Menu
    Baja --> Menu
    Listar --> Menu
```

### Ejemplo C · Validar una contraseña

```mermaid
flowchart TD
    Inicio([Inicio]) --> Leer[/Leer contraseña/]
    Leer --> Long{¿8 caracteres o más?}
    Long -- No --> Corta[Mostrar: demasiado corta]
    Long -- Sí --> Num{¿Contiene un número?}
    Num -- No --> SinNum[Mostrar: falta un número]
    Num -- Sí --> Ok[Guardar contraseña]
    Corta --> Fin([Fin])
    SinNum --> Fin
    Ok --> Fin
```

---

## 10. Errores típicos

| # | Error | Ejemplo que falla | Solución |
|---|-------|-------------------|----------|
| 1 | Paréntesis sin comillas | `A[Calcular (total)]` | `A["Calcular (total)"]` |
| 2 | `end` como etiqueta dentro de un subgrafo | `A[end]` | `A[Fin]` o `A["end"]` |
| 3 | Reutilizar el id con otra forma | `A[Inicio]` … `A{Decisión}` | Ids distintos para nodos distintos |
| 4 | Etiqueta de flecha sin espacios | `A --texto--> B` | `A -- texto --> B` o `A -->\|texto\| B` |
| 5 | Usar flechas de secuencia | `A ->> B` | `A --> B` |
| 6 | Olvidar el `end` de un subgrafo | `subgraph Uno` sin `end` | Añadir `end` |
| 7 | Comillas tipográficas | `A[“Hola”]` | `A["Hola"]` |
| 8 | Dos formas en la misma línea sin flecha | `A[Inicio] B[Fin]` | `A[Inicio] --> B[Fin]` |

---

## 11. Ejercicios

### Ejercicio 1 · Completa el cajero automático

Rellena los huecos (`???`) para que el algoritmo:

1. Lea el PIN.
2. Lo valide (máximo 3 intentos).
3. Si el saldo alcanza, entregue el dinero; si no, avise.

```text
flowchart TD
    Inicio([Inicio]) --> Leer[/Leer PIN/]
    Leer --> Pin{???}
    Pin -- No --> Intentos{¿Quedan intentos?}
    Intentos -- Sí --> Leer
    Intentos -- No --> Retener[Retener tarjeta]
    Pin -- Sí --> Importe[/Leer importe/]
    Importe --> Saldo{???}
    Saldo -- Sí --> Entregar[Entregar dinero]
    Saldo -- No --> Avisar[Mostrar: saldo insuficiente]
    Entregar --> Fin([Fin])
    Avisar --> Fin
    Retener --> Fin
```

<details>
<summary>Ver solución</summary>

```mermaid
flowchart TD
    Inicio([Inicio]) --> Leer[/Leer PIN/]
    Leer --> Pin{¿PIN correcto?}
    Pin -- No --> Intentos{¿Quedan intentos?}
    Intentos -- Sí --> Leer
    Intentos -- No --> Retener[Retener tarjeta]
    Pin -- Sí --> Importe[/Leer importe/]
    Importe --> Saldo{¿Saldo suficiente?}
    Saldo -- Sí --> Entregar[Entregar dinero]
    Saldo -- No --> Avisar[Mostrar: saldo insuficiente]
    Entregar --> Fin([Fin])
    Avisar --> Fin
    Retener --> Fin
```

</details>

### Ejercicio 2 · Corrige el diagrama roto

```text
flowchart TD
    subgraph Proceso
        A[Calcular (IVA)] --> B[end]
    end
    B -> C[Fin]
```

<details>
<summary>Ver solución</summary>

Hay tres errores:

1. `(IVA)` sin comillas → se entrecomilla la etiqueta.
2. `end` en minúsculas como etiqueta dentro del subgrafo → se renombra.
3. `->` no es una flecha válida en `flowchart` → `-->`.

```mermaid
flowchart TD
    subgraph Proceso
        A["Calcular (IVA)"] --> B[Fin del cálculo]
    end
    B --> C[Fin]
```

</details>

### Ejercicio 3 · Año bisiesto

Diseña el diagrama que decide si un año es bisiesto: **divisible por 4**, pero **no por 100**, salvo que sea **divisible por 400**.

<details>
<summary>Ver solución</summary>

```mermaid
flowchart TD
    Inicio([Inicio]) --> Leer[/Leer año/]
    Leer --> Div4{¿Divisible por 4?}
    Div4 -- No --> No[No bisiesto]
    Div4 -- Sí --> Div100{¿Divisible por 100?}
    Div100 -- No --> Si[Bisiesto]
    Div100 -- Sí --> Div400{¿Divisible por 400?}
    Div400 -- Sí --> Si
    Div400 -- No --> No
    Si --> Fin([Fin])
    No --> Fin
```

</details>

### Ejercicio 4 · Cuenta atrás

Dibuja un bucle que cuente desde un número `N` (leído por teclado) hasta 0 y muestre cada número.

<details>
<summary>Ver solución</summary>

```mermaid
flowchart TD
    Inicio([Inicio]) --> Leer[/Leer N/]
    Leer --> Cond{¿N ≥ 0?}
    Cond -- Sí --> Mostrar[/Mostrar N/]
    Mostrar --> Dec[N = N - 1]
    Dec --> Cond
    Cond -- No --> Fin([Fin])
```

</details>

### Ejercicio 5 · Reto: menú con módulos

Amplía el menú del ejemplo B para que «Dar de alta» y «Dar de baja» estén dentro de un subgrafo llamado `Gestión`.

<details>
<summary>Ver solución</summary>

```mermaid
flowchart TD
    Inicio([Inicio]) --> Menu[Mostrar menú]
    Menu --> Opcion{Opción elegida}
    subgraph Gestion [Gestión]
        Alta[Dar de alta]
        Baja[Dar de baja]
    end
    Opcion -- 1 --> Alta
    Opcion -- 2 --> Baja
    Opcion -- 3 --> Listar[Listar registros]
    Opcion -- 0 --> Salir([Salir])
    Alta --> Menu
    Baja --> Menu
    Listar --> Menu
```

</details>

---

## 12. Chuleta del bloque

| Necesito… | Escribo… |
|---|---|
| Inicio del diagrama | `flowchart TD` (o `LR`, `BT`, `RL`) |
| Proceso | `A[Texto]` |
| Inicio / fin | `A([Texto])` |
| Decisión | `A{¿Condición?}` |
| Entrada / salida | `A[/Texto/]` |
| Base de datos | `A[(Texto)]` |
| Flecha | `A --> B` |
| Flecha con etiqueta | `A -->\|sí\| B` |
| Bucle | flecha que vuelve a un nodo anterior |
| Agrupar | `subgraph Id [Título]` … `end` |
| Comentario | `%% texto` |
| Resaltar nodo | `A[Texto]:::clase` + `classDef clase fill:#...` |
