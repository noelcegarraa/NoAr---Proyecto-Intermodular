# Casos de uso y permisos

Sustituye al diagrama de las páginas 5 y 6 y a la tabla de permisos de la página 20 del documento inicial.

## Perfiles

- **Usuario común:** utiliza equipos de la organización y comunica sus averías.
- **Técnico:** mantiene el inventario, atiende incidencias, registra reparaciones y controla los componentes.
- **Administrador:** puede hacer lo mismo que un técnico y, además, gestiona usuarios, reparte el trabajo y retira equipos.

No hay registro público: las cuentas las crea el administrador.

## Vista general

Qué puede hacer cada perfil. La flecha `include` indica que esa acción necesita haber iniciado sesión.

```mermaid
flowchart LR
    usuario[Usuario común]
    tecnico[Técnico]
    admin[Administrador]

    u1([Consultar sus equipos])
    u2([Registrar incidencias])
    u3([Seguir sus incidencias])
    t1([Gestionar equipos])
    t2([Atender incidencias])
    t3([Registrar reparaciones])
    t4([Gestionar componentes])
    a1([Gestionar usuarios])
    a2([Repartir incidencias])
    a3([Retirar equipos])

    sesion([Iniciar sesión])

    usuario --- u1 & u2 & u3
    tecnico --- t1 & t2 & t3 & t4
    admin --- a1 & a2 & a3

    u1 & u2 & u3 -.->|include| sesion
    t1 & t2 & t3 & t4 -.->|include| sesion
    a1 & a2 & a3 -.->|include| sesion
```

Los perfiles son acumulativos: el técnico también puede hacer lo del usuario común, y el administrador, lo de ambos. No se dibuja para no repetir líneas.

## Recorridos

Los siguientes diagramas muestran el orden de los pasos dentro de la aplicación.

### Acceso, igual para todos

```mermaid
flowchart TB
    inicio([Iniciar sesión]) --> valida{¿Datos correctos y cuenta activa?}
    valida -->|No| error[Mensaje de error]
    error --> inicio
    valida -->|Sí| panel[Panel según el perfil]
    panel --> usar[Usar la aplicación]
    usar --> cerrar([Cerrar sesión])
```

La sesión se puede cerrar desde cualquier pantalla.

### Usuario común

```mermaid
flowchart TB
    usuario[Usuario común] --> sesion([Iniciar sesión])
    sesion --> panel[Panel con sus datos]

    panel --> equipos([Consultar sus equipos])
    equipos --> historial([Ver el historial de un equipo])

    panel --> registrar([Registrar una incidencia])
    registrar --> elegir[Elegir uno de sus equipos]
    elegir --> describir[Describir el problema]
    describir --> pendiente[Queda pendiente, con prioridad media]

    panel --> incidencias([Consultar sus incidencias])
    incidencias --> estado([Ver el estado de una incidencia])
```

### Técnico: incidencias y reparaciones

```mermaid
flowchart TB
    tecnico[Técnico] --> sesion([Iniciar sesión])
    sesion --> panel[Panel general]

    panel --> incidencias([Consultar las incidencias])
    incidencias --> prioridad([Ajustar la prioridad])
    incidencias --> asignarse([Asignarse una pendiente])
    asignarse --> necesita{¿Necesita reparación?}
    necesita -->|Sí| empezar[Pasarla a En reparación]
    empezar --> registrar([Registrar la reparación])
    registrar --> piezas[Añadir las piezas usadas]
    piezas --> resolver([Marcar la incidencia como resuelta])
    necesita -->|No| resolver

    panel --> reparaciones([Consultar las reparaciones])
    reparaciones --> editar([Editar las suyas])
    reparaciones --> directa([Registrar una sin incidencia])
```

### Técnico: equipos y componentes

```mermaid
flowchart TB
    tecnico[Técnico] --> sesion([Iniciar sesión])
    sesion --> panel[Panel general]

    panel --> inventario([Consultar el inventario])
    inventario --> gestionar([Crear o editar un equipo])
    inventario --> historial([Ver el historial de un equipo])

    panel --> cedido([Registrar un equipo cedido])
    cedido --> revisar[Revisarlo y repararlo si hace falta]
    revisar --> sirve{¿Se puede usar?}
    sirve -->|Sí| operativo([Borrar el disco y pasarlo a Operativo])
    sirve -->|No| recuperar([Recuperar las piezas útiles])
    recuperar --> baja[El administrador lo da de baja]

    panel --> componentes([Consultar los componentes])
    componentes --> movimientos([Anotar entradas y salidas])
```

### Administrador

Solo se muestra lo que añade a los perfiles anteriores. Además, puede cambiar el estado de cualquier incidencia, no solo de las asignadas a él.

```mermaid
flowchart TB
    admin[Administrador] --> sesion([Iniciar sesión])
    sesion --> panel[Panel general]

    panel --> usuarios([Gestionar usuarios])
    usuarios --> crear([Crear una cuenta])
    usuarios --> perfil([Cambiar el perfil])
    usuarios --> desactivar([Desactivar una cuenta])

    panel --> incidencias([Consultar las incidencias])
    incidencias --> asignar([Asignarla a cualquier técnico])

    panel --> retirar([Retirar un equipo])
    retirar --> tiene{¿Tiene historial?}
    tiene -->|Sí| abiertas[Resolver sus incidencias abiertas]
    abiertas --> baja([Darlo de baja])
    tiene -->|No| eliminar([Eliminarlo])

    panel --> reparaciones([Editar cualquier reparación])
```

El comparador entre reparar y sustituir está en reserva. Si se desarrolla, será una extensión opcional (`extend`) de «Registrar reparaciones», no un paso obligatorio.

## Tabla de permisos

| Acción | Usuario común | Técnico | Administrador |
|---|---|---|---|
| Iniciar y cerrar sesión | Sí | Sí | Sí |
| Ver el panel | Solo sus datos | General | General |
| Ver equipos | Solo los asignados | Todos | Todos |
| Ver el historial de un equipo | Solo los asignados | Todos | Todos |
| Crear y editar equipos | No | Sí | Sí |
| Registrar equipos cedidos | No | Sí | Sí |
| Pasar un equipo cedido a «Operativo» | No | Sí | Sí |
| Dar de baja equipos | No | No | Sí |
| Eliminar equipos sin historial | No | No | Sí |
| Registrar incidencias | De sus equipos | De cualquier equipo | De cualquier equipo |
| Ver incidencias | Solo las suyas | Todas | Todas |
| Asignar incidencias | No | Solo a sí mismo | A cualquier técnico |
| Cambiar la prioridad | No | Sí | Sí |
| Cambiar el estado | No | Solo las asignadas a él | Todas |
| Registrar reparaciones | No | Sí | Sí |
| Editar reparaciones | No | Solo las suyas | Todas |
| Gestionar componentes | No | Sí | Sí |
| Recuperar piezas de un equipo | No | Sí | Sí |
| Gestionar usuarios | No | No | Sí |

Todas las acciones, salvo iniciar sesión, requieren una sesión iniciada. Sin ella, el servidor responde con un error 401.

El servidor comprueba todos los permisos. Ocultar un botón en React es una ayuda visual, no una medida de seguridad.

## Estados de una incidencia

```mermaid
stateDiagram-v2
    state "Pendiente" as pendiente
    state "Asignada" as asignada
    state "En reparación" as reparacion
    state "Resuelta" as resuelta

    [*] --> pendiente
    pendiente --> asignada: se asigna un técnico
    asignada --> reparacion: empieza la intervención
    asignada --> resuelta: no necesita reparación
    reparacion --> resuelta: termina la intervención
    resuelta --> [*]
```

Toda incidencia nueva empieza con prioridad «media».

## Estados de un equipo

- **En desuso:** estado inicial de un equipo cedido. No se asigna a nadie ni admite incidencias hasta que se decide qué hacer con él.
- **Operativo:** estado inicial de un equipo propio.
- **En reparación:** al menos una de sus incidencias está en reparación.
- **De baja:** retirado. Conserva su historial y no admite incidencias nuevas.

Al resolverse la última incidencia en reparación, el equipo vuelve a «Operativo». Para darlo de baja, sus incidencias abiertas deben resolverse antes.

## Recorrido de un equipo cedido

1. El técnico lo registra con quién lo entrega y la fecha. Queda «En desuso».
2. Lo revisa. Si hace falta arreglarlo, registra una reparación sin incidencia.
3. Según el resultado:
   - **Se puede usar:** el técnico borra el disco, si tiene, y pasa el equipo a «Operativo».
   - **No compensa:** el técnico da entrada a las piezas útiles como componentes recuperados y el administrador da de baja el equipo.
