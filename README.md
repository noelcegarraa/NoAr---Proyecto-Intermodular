# NOAR Reboot

Aplicación web para gestionar el inventario, las incidencias y las reparaciones de equipos informáticos, y para reutilizar sus componentes.

Proyecto intermodular de Noel y Arnaldo.

## Estado

En fase de diseño. Todavía no hay código: primero se corrige la documentación de partida.

## Qué hace

- Mantiene un inventario de ordenadores, portátiles y periféricos.
- Permite comunicar averías y seguir su estado.
- Registra las reparaciones de cada equipo, con su diagnóstico, solución y coste.
- Controla las existencias de componentes, tanto nuevos como recuperados.
- Limita lo que puede hacer cada persona según su perfil: administrador, técnico o usuario común.

## Tecnologías

| Parte | Tecnología |
|---|---|
| Interfaz | React 19, Vite, React Router |
| API | Laravel 13, PHP 8.4 |
| Base de datos | MariaDB |
| Autenticación | Laravel Sanctum, con cookie de sesión |
| Servidor web | Apache |

## Organización prevista

```
backend/     API en Laravel: reglas, permisos y base de datos
frontend/    interfaz en React
docs/        documentación del proyecto
```

## Documentación

- [Decisiones técnicas](docs/decisiones.md)
- [Casos de uso y permisos](docs/casos-de-uso-y-permisos.md)
- [Modelo de datos](docs/modelo-datos.md)

Las instrucciones de instalación se añadirán cuando existan los proyectos de `backend/` y `frontend/`.
