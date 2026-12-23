# 04 · UML · Diagramas de secuencia

> **Objetivo del bloque:** representar cómo se comunican varios componentes a lo largo del tiempo: quién pide qué, en qué orden y quién responde.

## Índice del bloque

1. [¿Para qué sirve?](#1-para-qué-sirve)
2. [Elementos básicos](#2-elementos-básicos)
3. [Mensajes](#3-mensajes)
4. [Activaciones](#4-activaciones)
5. [Notas](#5-notas)
6. [Fragmentos combinados](#6-fragmentos-combinados)
7. [Numeración automática](#7-numeración-automática)
8. [Ejemplo completo: inicio de sesión](#8-ejemplo-completo-inicio-de-sesión)
9. [Ejemplo: compra online](#9-ejemplo-compra-online)
10. [Errores típicos](#10-errores-típicos)
11. [Ejercicios](#11-ejercicios)
12. [Chuleta del bloque](#12-chuleta-del-bloque)

---

## 1. ¿Para qué sirve?

El diagrama de secuencia muestra **interacciones en el tiempo**: los participantes (actores, sistemas, bases de datos) se colocan arriba y los mensajes caen en vertical, en orden cronológico.

Es ideal para documentar:

- Casos de uso (login, compra, reserva…).
- Protocolos entre frontend, backend y base de datos.
- Pruebas: qué mensajes debería intercambiar el sistema.

---

## 2. Elementos básicos

```mermaid
sequenceDiagram
    actor Usuario
    participant Navegador
    participant Servidor
    Usuario->>Navegador: escribe credenciales
    Navegador->>Servidor: POST /login
    Servidor-->>Navegador: 200 OK
    Navegador-->>Usuario: muestra el panel
```

| Elemento | Sintaxis | Notas |
|---|---|---|
| Actor | `actor Usuario` | Se dibuja como personas |
| Participante | `participant Servidor` | Caja y línea de vida |
| Alias | `participant S as Servidor web` | Para nombres con espacios |

> El **orden de las columnas** es el orden en que se declaran los participantes (o en que aparecen por primera vez). Declara todos al principio para controlarlo.

---

## 3. Mensajes

| Código | Se dibuja como | Uso típico |
|---|---|---|
| `A->>B: texto` | Flecha sólida con punta | Petición |
| `A-->>B: texto` | Flecha discontinua | Respuesta |
| `A->B: texto` | Línea sólida sin punta | Envío sin esperar respuesta |
| `A-xB: texto` | Línea con aspa | Mensaje que falla / destruye |
| `A-)B: texto` | Flecha abierta | Mensaje asíncrono |

Autollenado: si el destinatario es el propio emisor, el mensaje se dibuja como un rizo: `Web->>Web: actualiza stock`.

---

## 4. Activaciones

Una **activación** es la barra vertical que indica que un participante está procesando algo. Dos formas equivalentes:

```mermaid
sequenceDiagram
    participant Cliente
    participant Servidor
    Cliente->>+Servidor: petición
    Servidor-->>-Cliente: respuesta
```

- Forma larga: `activate Servidor` … `deactivate Servidor`.
- Forma corta: `->>+` activa y `-->>-` desactiva.

> Cada `activate` debería tener su `deactivate`. Si no cuadran, el diagrama no falla, pero se ve sucio.

---

## 5. Notas

```mermaid
sequenceDiagram
    participant Cliente
    participant Servidor
    Note over Cliente,Servidor: La conexión viaja cifrada (HTTPS)
    Cliente->>Servidor: GET /perfil
    Note right of Servidor: valida el token
    Servidor-->>Cliente: 200 OK
    Note left of Cliente: pinta los datos
```

| Sintaxis | Posición |
|---|---|
| `Note right of A: texto` | A la derecha de A |
| `Note left of A: texto` | A la izquierda de A |
| `Note over A: texto` | Encima de A |
| `Note over A,B: texto` | Abarcando de A a B |

> Para varias líneas usa `<br/>`: `Note over A,B: línea 1<br/>línea 2`.

---

## 6. Fragmentos combinados

Los fragmentos agrupan mensajes con una condición. **Todos se cierran con `end`.**

### `alt` / `else` (if / else)

```mermaid
sequenceDiagram
    participant Cliente
    participant Servidor
    Cliente->>Servidor: POST /login
    alt credenciales correctas
        Servidor-->>Cliente: 200 OK + token
    else credenciales incorrectas
        Servidor-->>Cliente: 401 Unauthorized
    end
```

### `opt` (if sin else)

```mermaid
sequenceDiagram
    participant Cliente
    participant Servidor
    Cliente->>Servidor: GET /datos
    opt hay caché
        Servidor-->>Cliente: respuesta desde caché
    end
    Servidor-->>Cliente: consulta a la base de datos
```

### `loop` (bucle)

```mermaid
sequenceDiagram
    participant Cliente
    participant Servidor
    loop cada 30 segundos
        Cliente->>Servidor: GET /estado
        Servidor-->>Cliente: estado actual
    end
```

### `par` (procesos en paralelo)

```mermaid
sequenceDiagram
    participant Orquestador
    participant Correo
    participant Log
    par enviar aviso
        Orquestador->>Correo: email de confirmación
    and registrar
        Orquestador->>Log: guarda traza
    end
```

### `break` y `critical`

```mermaid
sequenceDiagram
    participant Cliente
    participant Servidor
    critical transacción
        Cliente->>Servidor: cobrar y guardar pedido
    end
    break si el pago falla
        Servidor-->>Cliente: error de pago
    end
```

---

## 7. Numeración automática

Añade `autonumber` como primera línea (después de `sequenceDiagram`) y los mensajes se numeran solos:

```mermaid
sequenceDiagram
    autonumber
    participant A as Cliente
    participant B as Servidor
    A->>B: petición
    B-->>A: respuesta
```

---

## 8. Ejemplo completo: inicio de sesión

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuario
    participant N as Navegador
    participant S as Servidor
    participant DB as Base de datos

    U->>N: escribe usuario y contraseña
    N->>+S: POST /login
    S->>+DB: busca al usuario
    DB-->>-S: registro encontrado

    alt credenciales correctas
        S-->>N: 200 OK + token
        N-->>U: muestra el panel
    else credenciales incorrectas
        S-->>N: 401 Unauthorized
        N-->>U: muestra mensaje de error
    end

    deactivate S
```

---

## 9. Ejemplo: compra online

```mermaid
sequenceDiagram
    actor Cliente
    participant Web
    participant Pasarela as Pasarela de pago
    participant Almacen

    Cliente->>Web: confirma el pedido
    Web->>Pasarela: solicita el cobro
    alt pago aceptado
        Pasarela-->>Web: cobro aceptado
        loop por cada artículo
            Web->>Almacen: reserva el artículo
        end
        Web-->>Cliente: pedido confirmado
    else pago rechazado
        Pasarela-->>Web: cobro rechazado
        Web-->>Cliente: pago no realizado
    end
```

---

## 10. Errores típicos

| # | Error | Ejemplo que falla | Solución |
|---|-------|-------------------|----------|
| 1 | Participante con espacios sin alias | `participant Cliente Web` | `participant CW as Cliente Web` |
| 2 | Fragmento sin `end` | `alt hay datos` sin cerrar | Añadir `end` |
| 3 | Flechas de flowchart | `A --> B` | `A->>B` o `A-->>B` |
| 4 | Mensaje con `:` tipográfico | `A->>B: “hola”` | `A->>B: "hola"` |
| 5 | Usar una flecha con espacios | `A ->> B` | `A->>B` (sin espacios) |
| 6 | `activate` sin `deactivate` | `activate S` sin cierre | Añadir `deactivate S` |
| 7 | Declarar el participante después de usarlo | aparece al final | Declarar todo al principio |
| 8 | Mezclar `sequenceDiagram` con nodos `[ ]` | `A[Cliente]->>B[X]` | `participant A as Cliente` |

---

## 11. Ejercicios

### Ejercicio 1 · Cajero automático

Dibuja la secuencia: el `Cliente` retira dinero del `Cajero`, que consulta al `Banco`.

- El cliente mete la tarjeta y el PIN.
- `alt` PIN correcto: el cajero consulta el saldo; `alt` saldo suficiente: entrega dinero; `else` muestra aviso.
- `else` PIN incorrecto: el banco devuelve la tarjeta.

<details>
<summary>Ver solución</summary>

```mermaid
sequenceDiagram
    actor Cliente
    participant Cajero
    participant Banco

    Cliente->>Cajero: introduce tarjeta y PIN
    Cajero->>Banco: valida PIN
    alt PIN correcto
        Cajero->>Banco: consulta saldo
        alt saldo suficiente
            Banco-->>Cajero: saldo OK
            Cajero-->>Cliente: entrega dinero
        else saldo insuficiente
            Banco-->>Cajero: saldo insuficiente
            Cajero-->>Cliente: muestra aviso
        end
    else PIN incorrecto
        Banco-->>Cajero: PIN erróneo
        Cajero-->>Cliente: devuelve tarjeta
    end
```

</details>

### Ejercicio 2 · Formulario web

Modela el envío de un formulario: `Usuario` → `Navegador` → `Servidor` → `Base de datos`. Incluye la validación en el servidor con `alt` (datos válidos / inválidos) y una respuesta final al usuario.

<details>
<summary>Ver solución</summary>

```mermaid
sequenceDiagram
    actor Usuario
    participant Navegador
    participant Servidor
    participant BD as Base de datos

    Usuario->>Navegador: rellena y envía el formulario
    Navegador->>Servidor: POST /registro
    Servidor->>Servidor: valida los datos
    alt datos válidos
        Servidor->>BD: INSERT usuario
        BD-->>Servidor: id generado
        Servidor-->>Navegador: 201 Created
        Navegador-->>Usuario: muestra confirmación
    else datos inválidos
        Servidor-->>Navegador: 400 Bad Request
        Navegador-->>Usuario: muestra errores del formulario
    end
```

</details>

### Ejercicio 3 · Corrige el diagrama

```text
sequenceDiagram
    participant Cliente Web
    participant Servidor
    Cliente->>Servidor: GET /datos
    Servidor-->>Cliente: respuesta
    alt hay datos
        Servidor-->>Cliente: 200 OK
```

<details>
<summary>Ver solución</summary>

Dos errores:

1. `participant Cliente Web` → hace falta alias: `participant CW as Cliente Web`.
2. El `alt` no se cierra con `end`.

```mermaid
sequenceDiagram
    participant CW as Cliente Web
    participant Servidor
    CW->>Servidor: GET /datos
    Servidor-->>CW: respuesta
    alt hay datos
        Servidor-->>CW: 200 OK
    end
```

</details>

### Ejercicio 4 · Añade numeración y bucle

Toma este diagrama, numera los mensajes y repite la consulta cada 10 segundos:

```text
sequenceDiagram
    participant Monitor
    participant Servidor
    Monitor->>Servidor: GET /salud
    Servidor-->>Monitor: OK
```

<details>
<summary>Ver solución</summary>

```mermaid
sequenceDiagram
    autonumber
    participant Monitor
    participant Servidor
    loop cada 10 segundos
        Monitor->>Servidor: GET /salud
        Servidor-->>Monitor: OK
    end
```

</details>

### Ejercicio 5 · Reto: pago en paralelo

Diseña una secuencia donde, tras confirmar un pedido, se ejecuten **en paralelo** el envío del correo de confirmación y el registro en el log. Usa `par` y `and`.

<details>
<summary>Ver solución</summary>

```mermaid
sequenceDiagram
    actor Cliente
    participant Web
    participant Correo
    participant Log

    Cliente->>Web: confirma el pedido
    par enviar correo
        Web->>Correo: email de confirmación
    and registrar traza
        Web->>Log: guarda el evento
    end
    Web-->>Cliente: pedido registrado
```

</details>

---

## 12. Chuleta del bloque

| Necesito… | Escribo… |
|---|---|
| Iniciar | `sequenceDiagram` |
| Actor | `actor Usuario` |
| Participante | `participant S as Servidor` |
| Petición | `A->>B: texto` |
| Respuesta | `A-->>B: texto` |
| Activar / desactivar | `A->>+B:` … `B-->>-A:` |
| Nota | `Note over A,B: texto` |
| Condicional | `alt condición` … `else` … `end` |
| Opcional | `opt condición` … `end` |
| Bucle | `loop texto` … `end` |
| Paralelo | `par texto` … `and` … `end` |
| Numerar | `autonumber` |
