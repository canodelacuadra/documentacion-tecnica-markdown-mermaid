# 06 · Entidad-Relación (ER)

> **Objetivo del bloque:** modelar los datos de una aplicación antes de crear las tablas de la base de datos: qué entidades existen, qué atributos tienen y cómo se relacionan.

## Índice del bloque

1. [¿Para qué sirve?](#1-para-qué-sirve)
2. [Anatomía](#2-anatomía)
3. [Cardinalidades](#3-cardinalidades)
4. [Atributos](#4-atributos)
5. [Ejemplo: biblioteca](#5-ejemplo-biblioteca)
6. [Ejemplo: tienda online](#6-ejemplo-tienda-online)
7. [Relaciones no identificadoras](#7-relaciones-no-identificadoras)
8. [De diagrama a tablas](#8-de-diagrama-a-tablas)
9. [Errores típicos](#9-errores-típicos)
10. [Ejercicios](#10-ejercicios)
11. [Chuleta del bloque](#11-chuleta-del-bloque)

---

## 1. ¿Para qué sirve?

El **modelo entidad-relación (ER)** representa los datos de un sistema: las «cosas» que guardamos (entidades), sus datos (atributos) y cómo se conectan (relaciones con cardinalidad).

Se usa en la fase de **diseño** antes de escribir SQL:

```
modelo ER  →  tablas  →  SQL
```

Entender el ER es entender por qué una tabla tiene claves foráneas.

---

## 2. Anatomía

```mermaid
erDiagram
    CLIENTE ||--o{ PEDIDO : realiza
    PEDIDO ||--|{ LINEA_PEDIDO : contiene
```

| Elemento | Ejemplo | Notas |
|---|---|---|
| Entidad | `CLIENTE` | Por convención en MAYÚSCULAS, sin espacios |
| Relación | `||--o{` | Cardinalidad a cada lado |
| Etiqueta | `: realiza` | Verbo que describe la relación |
| Bloque de atributos | `CLIENTE { ... }` | Opcional |

> Un nombre de entidad compuesto se escribe con guion bajo: `LINEA_PEDIDO`, no `Línea Pedido`.

---

## 3. Cardinalidades

La notación es «pata de gallo» (*crow's foot*). La cardinalidad se escribe a cada lado de `--`:

| Significado | A la izquierda de `--` | A la derecha de `--` |
|---|---|---|
| Exactamente uno | `\|\|` | `\|\|` |
| Cero o uno | `\|o` | `o\|` |
| Uno o más | `}\|` | `\|{` |
| Cero o más | `}o` | `o{` |

Lectura de `CLIENTE ||--o{ PEDIDO : realiza`:

> **Un** cliente realiza **cero o muchos** pedidos.

Regla práctica: el símbolo que está junto a una entidad indica cuántas veces puede aparecer esa entidad en la relación. Junto a `CLIENTE` hay `||` (un cliente); junto a `PEDIDO` hay `o{` (muchos pedidos).

---

## 4. Atributos

```mermaid
erDiagram
    CLIENTE {
        int id PK
        string nombre
        string email UK "único"
        date fecha_alta
    }
    PEDIDO {
        int id PK
        int cliente_id FK
        date fecha
        decimal total
    }
    CLIENTE ||--o{ PEDIDO : realiza
```

Formato de cada línea dentro de `{ }`:

```text
tipo nombre [clave] ["comentario"]
```

| Marca | Significado |
|---|---|
| `PK` | Primary Key (clave primaria) |
| `FK` | Foreign Key (clave foránea) |
| `UK` | Unique Key (valor único) |

El tipo es texto libre (`int`, `string`, `date`, `decimal`, `bool`…). Lo importante es que sea coherente en todo el diagrama.

---

## 5. Ejemplo: biblioteca

```mermaid
erDiagram
    SOCIO ||--o{ PRESTAMO : solicita
    LIBRO ||--o{ PRESTAMO : se_presta
    SOCIO {
        int id PK
        string nombre
        string email UK
    }
    LIBRO {
        int id PK
        string isbn UK
        string titulo
        bool disponible
    }
    PRESTAMO {
        int id PK
        int socio_id FK
        int libro_id FK
        date fecha_inicio
        date fecha_fin
    }
```

Se lee: un socio solicita muchos préstamos; un libro se presta muchas veces; cada préstamo guarda **quién** (FK a socio) y **qué** (FK a libro).

---

## 6. Ejemplo: tienda online

```mermaid
erDiagram
    CLIENTE ||--o{ PEDIDO : realiza
    PEDIDO ||--|{ LINEA_PEDIDO : contiene
    PRODUCTO ||--o{ LINEA_PEDIDO : aparece_en
    CLIENTE {
        int id PK
        string nombre
        string email UK
    }
    PEDIDO {
        int id PK
        int cliente_id FK
        date fecha
        decimal total
    }
    LINEA_PEDIDO {
        int id PK
        int pedido_id FK
        int producto_id FK
        int cantidad
        decimal precio
    }
    PRODUCTO {
        int id PK
        string nombre
        decimal precio
        int stock
    }
```

Fíjate en `LINEA_PEDIDO`: es una entidad intermedia que resuelve el **muchos a muchos** entre pedidos y productos (un pedido tiene muchos productos y un producto aparece en muchos pedidos).

---

## 7. Relaciones no identificadoras

La línea puede ser discontinua (`..`) cuando la relación no forma parte de la identidad de la entidad:

```mermaid
erDiagram
    USUARIO }o..o{ ETIQUETA : usa
```

Es la misma idea que en el diagrama de clases: la relación existe, pero una entidad no «pertenece» a la otra.

---

## 8. De diagrama a tablas

Cada entidad se convierte en una tabla; cada relación 1:N se convierte en una FK en el lado «muchos»:

```text
CLIENTE ||--o{ PEDIDO
```

```sql
CREATE TABLE cliente (
    id      INTEGER PRIMARY KEY,
    nombre  VARCHAR(100),
    email   VARCHAR(100) UNIQUE
);

CREATE TABLE pedido (
    id          INTEGER PRIMARY KEY,
    cliente_id  INTEGER REFERENCES cliente(id),  -- FK
    fecha       DATE,
    total       DECIMAL(10,2)
);
```

Las relaciones **N:M** necesitan una tabla intermedia (por eso existe `LINEA_PEDIDO`).

---

## 9. Errores típicos

| # | Error | Ejemplo que falla | Solución |
|---|-------|-------------------|----------|
| 1 | Cardinalidad incompleta | `A --o{ B` | `A \|\|--o{ B` (dos caracteres por lado) |
| 2 | Espacios en el nombre de entidad | `LINEA PEDIDO` | `LINEA_PEDIDO` |
| 3 | Atributo fuera de las llaves | `CLIENTE int id` | `CLIENTE { int id }` |
| 4 | Llave sin cerrar | `CLIENTE {` sin `}` | Añadir `}` |
| 5 | Marca de clave en el lugar equivocado | `int PK id` | `int id PK` |
| 6 | Mezclar sintaxis con clases | `classDiagram` con `\|\|--o{` | Usar `erDiagram` |
| 7 | Entidad con acentos y espacios | `LÍNEA PEDIDO` | Sin espacios: `LINEA_PEDIDO` |
| 8 | Leer la cardinalidad al revés | `PEDIDO \|\|--o{ CLIENTE` | Piensa en la frase: «un cliente, muchos pedidos» |

---

## 10. Ejercicios

### Ejercicio 1 · Agenda de contactos

Modela `CONTACTO` (id PK, nombre) con muchos `TELEFONO` (id PK, numero, FK a contacto). Cardinalidad 1:N.

<details>
<summary>Ver solución</summary>

```mermaid
erDiagram
    CONTACTO ||--o{ TELEFONO : tiene
    CONTACTO {
        int id PK
        string nombre
    }
    TELEFONO {
        int id PK
        int contacto_id FK
        string numero
    }
```

</details>

### Ejercicio 2 · Corrige el diagrama

```text
erDiagram
    CLIENTE |--o{ PEDIDO : realiza
    PEDIDO {
        int id PK
    }
    int total
```

<details>
<summary>Ver solución</summary>

Errores:

1. Cardinalidad incompleta en el lado izquierdo: `|--o{` → `||--o{`.
2. `int total` está fuera del bloque de `PEDIDO`.

```mermaid
erDiagram
    CLIENTE ||--o{ PEDIDO : realiza
    PEDIDO {
        int id PK
        int total
    }
```

</details>

### Ejercicio 3 · Proveedores

A la tienda online, añade `PROVEEDOR` (id PK, nombre) que suministra productos (`PRODUCTO`, ya existente). Un proveedor suministra muchos productos; un producto puede venir de varios proveedores.

<details>
<summary>Ver solución</summary>

```mermaid
erDiagram
    PROVEEDOR }o--o{ PRODUCTO : suministra
    PROVEEDOR {
        int id PK
        string nombre
    }
    PRODUCTO {
        int id PK
        string nombre
        decimal precio
    }
```

Es un N:M: en la base de datos real necesitará una tabla intermedia `PROVEEDOR_PRODUCTO`.

</details>

### Ejercicio 4 · Hospital

Modela `PACIENTE`, `MEDICO` y `CITA`:

- Un paciente pide muchas citas.
- Un médico atiende muchas citas.
- Cada cita guarda fecha y diagnóstico.

<details>
<summary>Ver solución</summary>

```mermaid
erDiagram
    PACIENTE ||--o{ CITA : pide
    MEDICO ||--o{ CITA : atiende
    PACIENTE {
        int id PK
        string nombre
        date fecha_nacimiento
    }
    MEDICO {
        int id PK
        string nombre
        string especialidad
    }
    CITA {
        int id PK
        int paciente_id FK
        int medico_id FK
        datetime fecha
        string diagnostico
    }
```

</details>

### Ejercicio 5 · Reto: blog

Diseña el ER de un blog: `USUARIO`, `POST`, `COMENTARIO` y `ETIQUETA`. Un post tiene muchos comentarios; un post puede tener muchas etiquetas y una etiqueta muchos posts.

<details>
<summary>Ver solución</summary>

```mermaid
erDiagram
    USUARIO ||--o{ POST : escribe
    USUARIO ||--o{ COMENTARIO : publica
    POST ||--o{ COMENTARIO : recibe
    POST }o--o{ ETIQUETA : tiene
    USUARIO {
        int id PK
        string nombre
        string email UK
    }
    POST {
        int id PK
        int autor_id FK
        string titulo
        text contenido
        date fecha
    }
    COMENTARIO {
        int id PK
        int post_id FK
        int autor_id FK
        text texto
        datetime fecha
    }
    ETIQUETA {
        int id PK
        string nombre UK
    }
```

</details>

---

## 11. Chuleta del bloque

| Necesito… | Escribo… |
|---|---|
| Iniciar | `erDiagram` |
| Relación 1:N | `A \|\|--o{ B : verbo` |
| Relación 1:1 | `A \|\|--\|\| B : verbo` |
| Relación N:M | `A }o--o{ B : verbo` |
| Relación opcional | `A \|o--o{ B : verbo` |
| No identificadora | `A \|\|..o{ B : verbo` |
| Atributos | `ENTIDAD { int id PK }` |
| Clave foránea | `int otra_id FK` |
| Valor único | `string email UK` |
| Comentario | `int id PK "autoincremental"` |
