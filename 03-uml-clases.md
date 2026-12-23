# 03 · UML · Diagramas de clases

> **Objetivo del bloque:** representar la estructura estática de un sistema orientado a objetos: clases, atributos, métodos y relaciones.

## Índice del bloque

1. [¿Qué es UML?](#1-qué-es-uml)
2. [Anatomía de una clase](#2-anatomía-de-una-clase)
3. [Visibilidad](#3-visibilidad)
4. [Relaciones entre clases](#4-relaciones-entre-clases)
5. [Multiplicidad](#5-multiplicidad)
6. [Ejemplo completo: biblioteca](#6-ejemplo-completo-biblioteca)
7. [Notas](#7-notas)
8. [Errores típicos](#8-errores-típicos)
9. [Ejercicios](#9-ejercicios)
10. [Chuleta del bloque](#10-chuleta-del-bloque)

---

## 1. ¿Qué es UML?

**UML** (*Unified Modeling Language*) es la notación estándar para documentar sistemas orientados a objetos. No es un lenguaje de programación: es un **lenguaje de modelado** con símbolos acordados.

Los diagramas UML se usan en las fases de **análisis y diseño** del ciclo de vida. En este bloque vemos el más importante: el **diagrama de clases**, que describe la estructura estática del sistema (qué clases existen y cómo se relacionan).

Mermaid implementa un subconjunto de UML: suficiente para documentar con claridad en clase y en proyectos reales.

---

## 2. Anatomía de una clase

```mermaid
classDiagram
    class CuentaBancaria {
        -String titular
        -double saldo
        +ingresar(cantidad) void
        +retirar(cantidad) void
        +consultarSaldo() double
    }
```

El cuerpo `{ }` tiene tres zonas separables:

| Zona | Ejemplo | Formato |
|---|---|---|
| Atributos | `-String titular` | `visibilidad Tipo nombre` |
| Métodos | `+ingresar(cantidad) void` | `visibilidad nombre(parámetros) retorno` |

> El tipo de retorno es opcional: `+ingresar(cantidad)` también es válido.

También existe la forma «declarativa», útil para clases largas:

```text
class CuentaBancaria
CuentaBancaria : -String titular
CuentaBancaria : +ingresar(cantidad) void
```

---

## 3. Visibilidad

| Símbolo | Visibilidad | Quién puede usarlo |
|---|---|---|
| `+` | pública | Cualquier clase |
| `-` | privada | Solo la propia clase |
| `#` | protegida | La clase y sus subclases |
| `~` | de paquete | Clases del mismo paquete |

Es el mismo concepto de encapsulación que en el código: atributos privados, métodos públicos.

---

## 4. Relaciones entre clases

```mermaid
classDiagram
    Animal <|-- Perro : es un
    Pedido *-- LineaPedido : contiene
    Cliente o-- Pedido : tiene
    Cliente --> Direccion : conoce
    Pedido ..> Facturacion : usa
```

| Relación | Sintaxis | Significado | Se lee |
|---|---|---|---|
| **Herencia** | `Base <\|-- Hija` | «es un» | Hija **es una** Base |
| **Composición** | `Todo *-- Parte` | «parte inseparable» | Todo **está hecho de** Parte |
| **Agregación** | `Todo o-- Parte` | «tiene» débil | Todo **tiene** Partes |
| **Asociación** | `A --> B` | conoce / usa | A **se relaciona con** B |
| **Dependencia** | `A ..> B` | uso puntual | A **depende de** B |
| **Realización** | `Interfaz <\|.. Clase` | implementa | Clase **implementa** Interfaz |
| **Enlace** | `A -- B` | relación simple | sin dirección |

### La regla de oro de la herencia

El **triángulo apunta siempre a la clase base**:

```mermaid
classDiagram
    Vehiculo <|-- Coche
    Vehiculo <|-- Bicicleta
    class Vehiculo {
        +mover() void
    }
    class Coche {
        +int puertas
    }
    class Bicicleta {
        +bool manillar
    }
```

### Composición vs. agregación

Es la duda clásica:

| | Composición `*--` | Agregación `o--` |
|---|---|---|
| Fuerza | Fuerte | Débil |
| Si muere el todo… | …la parte también | …la parte sigue viva |
| Ejemplo | `Pedido *-- LineaPedido` | `Universidad o-- Profesor` |
| Rombo | Relleno, en el todo | Hueco, en el todo |

---

## 5. Multiplicidad

Indica cuántas instancias de una clase participan en la relación:

```mermaid
classDiagram
    Cliente "1" --> "0..*" Pedido : realiza
    Pedido "1" *-- "1..*" LineaPedido : contiene
```

| Notación | Significado |
|---|---|
| `"1"` | Exactamente una |
| `"0..1"` | Cero o una |
| `"*"` o `"0..*"` | Cero o muchas |
| `"1..*"` | Una o muchas |

Se lee: **un** cliente realiza **cero o muchos** pedidos; **un** pedido contiene **una o muchas** líneas.

> Escribe siempre la multiplicidad entre comillas: `"0..*"`.

---

## 6. Ejemplo completo: biblioteca

```mermaid
classDiagram
    class Biblioteca {
        -String nombre
        +prestar(libro, socio) Prestamo
        +devolver(prestamo) void
    }
    class Socio {
        -String nombre
        -String email
        +puedePedir() bool
    }
    class Libro {
        -String isbn
        -String titulo
        -bool disponible
        +estaDisponible() bool
    }
    class Prestamo {
        -Date fechaInicio
        -Date fechaDevolucion
        +estaVencido() bool
    }
    Biblioteca "1" o-- "0..*" Libro : tiene
    Biblioteca "1" o-- "0..*" Socio : registra
    Socio "1" --> "0..*" Prestamo : solicita
    Prestamo "0..*" --> "1" Libro : incluye
```

Lectura del modelo:

- Una **biblioteca** tiene muchos **libros** y muchos **socios** (agregación: si cierra la biblioteca, los libros siguen existiendo).
- Un **socio** solicita muchos **préstamos**.
- Cada **préstamo** incluye un **libro**.

---

## 7. Notas

Puedes añadir aclaraciones con `note for`:

```mermaid
classDiagram
    class Pedido {
        +calcularTotal() double
    }
    note for Pedido "El total incluye IVA"
```

---

## 8. Errores típicos

| # | Error | Ejemplo que falla | Solución |
|---|-------|-------------------|----------|
| 1 | Herencia invertida | `Perro <\|-- Animal` | `Animal <\|-- Perro` (triángulo a la base) |
| 2 | Multiplicidad sin comillas | `Cliente 1 --> 0..* Pedido` | `Cliente "1" --> "0..*" Pedido` |
| 3 | Nombre de clase con espacios | `class Cuenta Bancaria` | `CuentaBancaria` o `Cuenta_Bancaria` |
| 4 | Confundir composición y agregación | `Coche o-- Motor` | Si el motor muere con el coche: `*--` |
| 5 | Llave sin cerrar | `class A {` sin `}` | Añadir `}` |
| 6 | Mezclar sintaxis con flowchart | `A[Cuenta] --> B[Saldo]` | `Cuenta --> Saldo` |
| 7 | Poner la flecha al revés en asociación | `Pedido <-- Cliente` | Mejor `Cliente --> Pedido : realiza` |

---

## 9. Ejercicios

### Ejercicio 1 · Primera clase

Modela una clase `CuentaBancaria` con dos atributos privados (`titular` de tipo `String`, `saldo` de tipo `double`) y tres métodos públicos: `ingresar(cantidad)`, `retirar(cantidad)` y `consultarSaldo()`.

<details>
<summary>Ver solución</summary>

```mermaid
classDiagram
    class CuentaBancaria {
        -String titular
        -double saldo
        +ingresar(cantidad) void
        +retirar(cantidad) void
        +consultarSaldo() double
    }
```

</details>

### Ejercicio 2 · Herencia

Crea una clase base `Figura` con el método `area() double` y dos hijas: `Circulo` (atributo `radio`) y `Rectangulo` (atributos `base` y `altura`), que hereden de `Figura`.

<details>
<summary>Ver solución</summary>

```mermaid
classDiagram
    class Figura {
        +area() double
    }
    class Circulo {
        -double radio
        +area() double
    }
    class Rectangulo {
        -double base
        -double altura
        +area() double
    }
    Figura <|-- Circulo
    Figura <|-- Rectangulo
```

</details>

### Ejercicio 3 · Composición y agregación

Modela:

- Un `Coche` está formado por un `Motor` (composición).
- Un `Garaje` guarda muchos `Coche` (agregación).

<details>
<summary>Ver solución</summary>

```mermaid
classDiagram
    Coche *-- "1" Motor : lleva
    Garaje o-- "0..*" Coche : guarda
    class Coche {
        -String matricula
    }
    class Motor {
        -int caballos
    }
    class Garaje {
        -String direccion
    }
```

Se lee: un coche lleva **un** motor (y si el coche se destruye, el motor también); un garaje guarda **cero o muchos** coches, que pueden existir sin garaje.

</details>

### Ejercicio 4 · Corrige el diagrama

```text
classDiagram
    class Perro {
        +ladrar() void
    }
    Perro --> Animal : hereda
```

<details>
<summary>Ver solución</summary>

`-->` es una asociación, no una herencia. El triángulo debe apuntar a la clase base:

```mermaid
classDiagram
    class Animal {
        +comer() void
    }
    class Perro {
        +ladrar() void
    }
    Animal <|-- Perro : hereda
```

</details>

### Ejercicio 5 · Reto: tienda online

Modela `Cliente`, `Pedido`, `LineaPedido` y `Producto` con sus relaciones y multiplicidades.

<details>
<summary>Ver solución</summary>

```mermaid
classDiagram
    class Cliente {
        -String nombre
        -String email
    }
    class Pedido {
        -Date fecha
        +calcularTotal() double
    }
    class LineaPedido {
        -int cantidad
        +subtotal() double
    }
    class Producto {
        -String nombre
        -double precio
    }
    Cliente "1" --> "0..*" Pedido : realiza
    Pedido "1" *-- "1..*" LineaPedido : contiene
    LineaPedido "0..*" --> "1" Producto : referencia
```

</details>

---

## 10. Chuleta del bloque

| Necesito… | Escribo… |
|---|---|
| Iniciar | `classDiagram` |
| Definir clase | `class Nombre { ... }` |
| Atributo | `-String nombre` |
| Método | `+metodo(args) retorno` |
| Herencia | `Base <\|-- Hija` |
| Composición | `Todo *-- Parte` |
| Agregación | `Todo o-- Parte` |
| Asociación | `A --> B : verbo` |
| Dependencia | `A ..> B` |
| Multiplicidad | `"1" --> "0..*"` |
| Nota | `note for Clase "texto"` |
