# Modelo de datos

Sustituye al diagrama de la página 14 del documento inicial, que no incluía usuarios, incidencias ni reparaciones. Parte de las entidades descritas en la página 12.

## Diagrama entidad-relación

```mermaid
erDiagram
    users |o--o{ equipos : "tiene asignados"
    users ||--o{ incidencias : "registra"
    users |o--o{ incidencias : "atiende"
    users ||--o{ reparaciones : "realiza"
    users ||--o{ movimientos_componente : "anota"
    equipos ||--o{ incidencias : "sufre"
    equipos ||--o{ reparaciones : "recibe"
    incidencias |o--o{ reparaciones : "origina"
    reparaciones ||--o{ componente_reparacion : "utiliza"
    componentes ||--o{ componente_reparacion : "se usa en"
    componentes ||--o{ movimientos_componente : "registra"
    reparaciones |o--o{ movimientos_componente : "provoca"
    equipos |o--o{ movimientos_componente : "aporta piezas"

    users {
        bigint id PK
        varchar name
        varchar email UK
        varchar password
        enum rol
        boolean activo
    }
    equipos {
        bigint id PK
        bigint user_id FK
        enum tipo
        varchar marca
        varchar modelo
        varchar numero_serie UK
        varchar ubicacion
        date fecha_adquisicion
        enum estado
        enum origen
        varchar cedido_por
        date fecha_cesion
    }
    incidencias {
        bigint id PK
        bigint equipo_id FK
        bigint creada_por FK
        bigint tecnico_id FK
        text descripcion
        enum prioridad
        enum estado
        datetime fecha_resolucion
    }
    reparaciones {
        bigint id PK
        bigint equipo_id FK
        bigint incidencia_id FK
        bigint tecnico_id FK
        text diagnostico
        text solucion
        date fecha
        decimal coste
    }
    componentes {
        bigint id PK
        varchar nombre
        text descripcion
        int cantidad
        enum estado
    }
    componente_reparacion {
        bigint id PK
        bigint componente_id FK
        bigint reparacion_id FK
        int cantidad
    }
    movimientos_componente {
        bigint id PK
        bigint componente_id FK
        bigint reparacion_id FK
        bigint equipo_origen_id FK
        bigint user_id FK
        enum tipo
        int cantidad
    }
```

Todas las tablas tienen además `created_at` y `updated_at`, que Laravel rellena solo. La fecha de una incidencia o de un movimiento es su `created_at`.

## Valores permitidos (enums)

| Campo | Valores |
|---|---|
| `users.rol` | administrador, tecnico, usuario |
| `equipos.tipo` | ordenador, portatil, periferico |
| `equipos.estado` | en_desuso, operativo, en_reparacion, baja |
| `equipos.origen` | propio, cedido |
| `incidencias.prioridad` | baja, media (inicial), alta |
| `incidencias.estado` | pendiente, asignada, en_reparacion, resuelta |
| `componentes.estado` | nuevo, recuperado |
| `movimientos_componente.tipo` | entrada, salida, reutilizacion |

## Campos que pueden quedar vacíos (nullable)

| Campo | Cuándo |
|---|---|
| `equipos.user_id` | El equipo no está asignado a nadie |
| `equipos.numero_serie` | El dispositivo no tiene, algo habitual en periféricos |
| `equipos.fecha_adquisicion` | No se conoce |
| `equipos.cedido_por` y `equipos.fecha_cesion` | El equipo es propio |
| `incidencias.tecnico_id` | Todavía está pendiente |
| `incidencias.fecha_resolucion` | Todavía no está resuelta |
| `reparaciones.incidencia_id` | Es una intervención sin avería previa, como una ampliación |
| `reparaciones.solucion` | La reparación no ha terminado |
| `componentes.descripcion` | No hace falta |
| `movimientos_componente.reparacion_id` | El movimiento no viene de una reparación, como una compra |
| `movimientos_componente.equipo_origen_id` | La pieza no se ha recuperado de un equipo |

El resto son obligatorios.

## Por qué hay siete tablas

- **`componente_reparacion`** existe porque una reparación usa varios componentes y un componente aparece en varias reparaciones. También guarda cuántas unidades se usaron.
- **`movimientos_componente`** guarda la historia de las existencias; `componentes.cantidad` guarda el total actual para no recalcularlo en cada consulta.
- **Marca, modelo y ubicación** son texto. El documento inicial proponía una tabla para cada una, pero la aplicación no necesita gestionarlas por separado.
- **Quien cede un equipo** se guarda como texto en `equipos`. No hay tabla de clientes porque no entran en la aplicación.
- **`users`** conserva el nombre y los campos habituales de Laravel para que la autenticación funcione sin configuración adicional.

Laravel añadirá sus propias tablas internas, por ejemplo para las sesiones. No forman parte de este modelo.

## Reglas de integridad

1. No se puede borrar un registro del que dependen otros. Los usuarios se desactivan y los equipos con historial se dan de baja.
2. Si una reparación viene de una incidencia, ambas deben ser del mismo equipo.
3. Solo un técnico o un administrador puede figurar como responsable de una incidencia o reparación.
4. Un componente aparece una sola vez en cada reparación, con su cantidad.
5. La cantidad de un componente nunca es negativa.
6. Usar un componente resta existencias y crea su movimiento en la misma transacción: o se guardan ambos cambios o ninguno.
7. Al usar una pieza en una reparación, el movimiento es «salida» si era nueva y «reutilizacion» si era recuperada.
8. Un equipo cedido debe indicar quién lo cede y cuándo. Uno propio deja esos campos vacíos.
9. Solo un equipo cedido puede estar «en_desuso», y mientras lo esté no tiene usuario asignado ni incidencias nuevas.
10. Solo se recuperan piezas de equipos en desuso o de baja. Entran como «entrada», en un componente «recuperado» y con su `equipo_origen_id`.

Las reglas 1, 4 y 5 las puede garantizar la base de datos. Las demás las comprobará Laravel.

## Códigos visibles

Códigos como `EQ-014`, `INC-024` o `REP-012` se forman a partir del `id`. No se guardan, para evitar que código e identificador se contradigan.
