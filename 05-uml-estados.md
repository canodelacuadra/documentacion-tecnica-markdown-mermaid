# 05 · UML · Diagramas de estados

> **Objetivo del bloque:** describir el ciclo de vida de un objeto o proceso: qué estados puede tener y qué eventos provocan cada cambio.

## Índice del bloque

1. [¿Para qué sirve?](#1-para-qué-sirve)
2. [Anatomía básica](#2-anatomía-básica)
3. [Alias y descripciones](#3-alias-y-descripciones)
4. [Estados compuestos](#4-estados-compuestos)
5. [Concurrencia](#5-concurrencia)
6. [Estados de decisión](#6-estados-de-decisión)
7. [Notas](#7-notas)
8. [Ejemplo completo: ciclo de vida de un pedido](#8-ejemplo-completo-ciclo-de-vida-de-un-pedido)
9. [Errores típicos](#9-errores-típicos)
10. [Ejercicios](#10-ejercicios)
11. [Chuleta del bloque](#11-chuleta-del-bloque)

---

## 1. ¿Para qué sirve?

Una **máquina de estados** describe todo lo que le puede pasar a algo a lo largo de su vida: un pedido, una cuenta de usuario, un documento, un examen o una conexión.

Se usa muchísimo en desarrollo web:

- Estados de un pedido (borrador → pagado → enviado…).
- Estados de una cuenta (pendiente de verificación → activa → suspendida).
- Estados de una descarga o de una tarea en segundo plano.

> Idea clave: en un estado concreto **solo pasan ciertas cosas**. La transición indica el evento que provoca el cambio.

---

## 2. Anatomía básica

```mermaid
stateDiagram-v2
    [*] --> Rojo
    Rojo --> Verde : esperar 30 s
    Verde --> Amarillo : esperar 20 s
    Amarillo --> Rojo : esperar 5 s
```

| Elemento | Sintaxis | Significado |
|---|---|---|
| Inicio | `[*] --> Estado` | Punto de entrada |
| Fin | `Estado --> [*]` | Punto final |
| Transición | `A --> B : evento` | Cambio de estado |
| Estado | cualquier nombre | Estado en sí |

Reglas:

- La palabra clave moderna es **`stateDiagram-v2`** (existe `stateDiagram`, la versión antigua; usa la v2).
- La flecha es siempre `-->`.
- Todo lo que va después de `:` es texto libre: el evento, una condición, una acción: `pagado [importe > 0] / emitir factura`.

---

## 3. Alias y descripciones

Si el estado lleva espacios o tildes raras, dale un alias corto:

```mermaid
stateDiagram-v2
    [*] --> Borrador
    state "En revisión" as Revision
    Borrador --> Revision : enviar()
    Revision --> Publicado : aprobar()
    Revision --> Borrador : rechazar()
    Publicado --> [*]
```

| Parte | Ejemplo |
|---|---|
| Texto visible | `"En revisión"` (entre comillas) |
| Alias interno | `Revision` (sin espacios, se usa en las transiciones) |

---

## 4. Estados compuestos

Un estado puede contener a su vez una máquina de estados (se dibuja como una caja anidada):

```mermaid
stateDiagram-v2
    [*] --> Activo
    state Activo {
        [*] --> Esperando
        Esperando --> Procesando : llega petición
        Procesando --> Esperando : termina
    }
    Activo --> Bloqueado : error grave
    Bloqueado --> Activo : reiniciar
    Activo --> [*]
```

Se cierra con `}`. Útil para no llenar el diagrama de detalles: el estado `Activo` esconde su complejidad interna.

> Puedes añadir `direction LR` dentro del bloque para orientar el subdiagrama.

---

## 5. Concurrencia

Dos o más regiones que ocurren **a la vez** dentro del mismo estado se separan con una línea `--`:

```mermaid
stateDiagram-v2
    [*] --> Sesion
    state Sesion {
        [*] --> Reproduciendo
        --
        [*] --> Mostrando
    }
```

Se lee: mientras la sesión está activa, el audio se reproduce **y** la interfaz muestra contenido en paralelo.

---

## 6. Estados de decisión

Un **choice** es un punto donde la siguiente transición depende de una condición. Se dibuja como un rombo:

```mermaid
stateDiagram-v2
    state decision <<choice>>
    [*] --> Enviado
    Enviado --> decision : revisar()
    decision --> Publicado : correcto
    decision --> Borrador : faltan cambios
    Borrador --> Enviado : corregir()
    Publicado --> [*]
```

---

## 7. Notas

```mermaid
stateDiagram-v2
    [*] --> Revision
    Revision --> Publicado : aprobar()
    note right of Revision : Lo revisa el tutor
```

| Sintaxis | Posición |
|---|---|
| `note right of Estado : texto` | A la derecha |
| `note left of Estado : texto` | A la izquierda |

---

## 8. Ejemplo completo: ciclo de vida de un pedido

```mermaid
stateDiagram-v2
    [*] --> Borrador
    Borrador --> Confirmado : confirmar()
    Confirmado --> Preparando : pagar()
    Preparando --> Enviado : empaquetar()
    Enviado --> Entregado : recibir()
    Entregado --> [*]

    Borrador --> Cancelado : cancelar()
    Confirmado --> Cancelado : cancelar()
    Preparando --> Cancelado : cancelar()
    Enviado --> Devolucion : devolver()
    Devolucion --> [*]
    Cancelado --> [*]
```

Observa:

- Un pedido **no** puede cancelarse cuando ya está entregado: no hay transición `Entregado --> Cancelado`.
- Desde `Borrador`, `Confirmado` y `Preparando` sí se puede cancelar.
- `Cancelado` y `Devolucion` son estados finales.

---

## 9. Errores típicos

| # | Error | Ejemplo que falla | Solución |
|---|-------|-------------------|----------|
| 1 | Usar la versión antigua | `stateDiagram` | `stateDiagram-v2` |
| 2 | Flecha incorrecta | `A -> B` | `A --> B` |
| 3 | Estado con espacios sin alias | `Revisión final --> Publicado` | `state "Revisión final" as Revision` |
| 4 | Bloque compuesto sin cerrar | `state X {` sin `}` | Añadir `}` |
| 5 | Nota sin `:` | `note right of A` | `note right of A : texto` |
| 6 | Olvidar el estado inicial | ningún `[*] -->` | Añadirlo |
| 7 | Mezclar sintaxis con flowchart | `A[Estado] --> B` | `A --> B` |
| 8 | Comillas tipográficas | `state “En curso” as X` | `state "En curso" as X` |

---

## 10. Ejercicios

### Ejercicio 1 · Máquina expendedora

Modela: `Esperando` → `Cobrando` (al elegir producto) → `Entregando` → `Esperando`. Si se cancela, vuelve a `Esperando`. Marca inicio y fin.

<details>
<summary>Ver solución</summary>

```mermaid
stateDiagram-v2
    [*] --> Esperando
    Esperando --> Cobrando : elegir producto
    Cobrando --> Entregando : pago OK
    Cobrando --> Esperando : cancelar
    Entregando --> Esperando : producto entregado
    Esperando --> [*]
```

</details>

### Ejercicio 2 · Cuenta de usuario

Modela una cuenta con los estados `Pendiente`, `Activa`, `Suspendida` y `Baja`:

- `Pendiente` → `Activa` al verificar el email.
- `Activa` → `Suspendida` si hay un uso indebido.
- `Suspendida` → `Activa` al apelar.
- `Activa` o `Suspendida` → `Baja` si se elimina la cuenta.

<details>
<summary>Ver solución</summary>

```mermaid
stateDiagram-v2
    [*] --> Pendiente
    Pendiente --> Activa : verificar email
    Activa --> Suspendida : uso indebido
    Suspendida --> Activa : apelación aceptada
    Activa --> Baja : eliminar cuenta
    Suspendida --> Baja : eliminar cuenta
    Baja --> [*]
```

</details>

### Ejercicio 3 · Corrige el diagrama

```text
stateDiagram
    [*] --> En curso
    En curso -> Revisión : entregar
    state Revisión {
        [*] --> Aprobado
```

<details>
<summary>Ver solución</summary>

Errores:

1. `stateDiagram` → usar `stateDiagram-v2`.
2. `En curso` tiene espacios: alias o comillas.
3. `->` → `-->`.
4. El bloque `state Revisión {` no está cerrado.

```mermaid
stateDiagram-v2
    [*] --> EnCurso
    state "En curso" as EnCurso
    state "Revisión" as Revision
    EnCurso --> Revision : entregar
    state Revision {
        [*] --> Aprobado
    }
```

> En la solución se usa el alias tanto para el estado como para el bloque compuesto.

</details>

### Ejercicio 4 · Estado compuesto

Modela un descargador de archivos: el estado `Descargando` contiene `Conectando`, `Transfiriendo` y `Finalizando`. Fuera, `Descargando` puede pasar a `Pausado` o `Cancelado`.

<details>
<summary>Ver solución</summary>

```mermaid
stateDiagram-v2
    [*] --> Descargando
    state Descargando {
        [*] --> Conectando
        Conectando --> Transfiriendo : conexión establecida
        Transfiriendo --> Finalizando : datos completos
        Finalizando --> [*]
    }
    Descargando --> Pausado : pausar()
    Pausado --> Descargando : reanudar()
    Descargando --> Cancelado : cancelar()
    Cancelado --> [*]
```

</details>

### Ejercicio 5 · Reto: reproductor con concurrencia

Modela una `Sesion` en la que, a la vez, ocurren la `Reproduccion` de audio y la `Visualizacion` en pantalla. Usa `--`.

<details>
<summary>Ver solución</summary>

```mermaid
stateDiagram-v2
    [*] --> Sesion
    state Sesion {
        [*] --> Reproduciendo
        --
        [*] --> Mostrando
    }
    Sesion --> Detenida : stop()
    Detenida --> [*]
```

</details>

---

## 11. Chuleta del bloque

| Necesito… | Escribo… |
|---|---|
| Iniciar | `stateDiagram-v2` |
| Estado inicial | `[*] --> Estado` |
| Estado final | `Estado --> [*]` |
| Transición | `A --> B : evento` |
| Alias | `state "En revisión" as Revision` |
| Estado compuesto | `state Bloque { ... }` |
| Concurrencia | regiones separadas por `--` |
| Decisión | `state X <<choice>>` |
| Nota | `note right of A : texto` |
| Orientación | `direction LR` |
