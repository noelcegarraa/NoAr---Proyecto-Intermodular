# Decisiones técnicas

Registro de qué se ha elegido, qué se ha descartado y por qué. Si una decisión cambia, se añade una nueva entrada en lugar de borrar la anterior.

El «documento inicial» es la entrega con el diagrama de Gantt, enviada en el aula virtual de Proyecto Intermodular.

## Decisiones tomadas

### D1. API en Laravel e interfaz en React

- **Fecha:** 29-12-2026
- **Motivo:** Al estar trabajando en clase con Laravel y React, es lo que usaremos.
- **Consecuencia:** Laravel solo devuelve JSON y React dibuja todas las pantallas. 

### D2. MariaDB con migraciones de Laravel

- **Fecha:** 29-12-2026
- **Motivo:** las migraciones crean las tablas desde código, así que cada cambio queda en Git.
- **Descartado:** mantener a mano un archivo `noar_reboot.sql`.

### D3. Autenticación con Sanctum y cookie de sesión

- **Fecha:** 29-12-2026
- **Motivo:** React y Laravel están separados, así que la API necesita saber qué usuario hace cada petición. Sanctum es la librería oficial de Laravel para eso. Usamos una cookie de sesión porque JavaScript no puede leerla, y así es más difícil que un código malicioso robe la sesión.
- **Descartado:** tokens JWT en `localStorage`.

### D4. Permisos con una columna `rol` y Policies

- **Fecha:** 29-12-2026
- **Motivo:** solo hay tres perfiles y no van a cambiar, así que basta con una columna `rol`. Las Policies comprueban los permisos en Laravel, porque ocultar un botón en React no impide enviar la petición.
- **Descartado:** una librería como Spatie Laravel Permission, pensada para crear roles y permisos desde la aplicación. No lo necesitamos.

### D5. Diseño con CSS propio a partir de Figma

- **Fecha:** 29-12-2026
- **Motivo:** ya tenemos las pantallas principales diseñadas en Figma, así que escribimos nuestro propio CSS para seguirlas.
- **Cómo:** los colores y espacios se guardan como variables CSS. Las piezas que se repiten, como botones, tablas y etiquetas de estado, son componentes de React que se reutilizan en todas las pantallas. La adaptación a móvil se hace con media queries.
- **Pantallas sin diseñar:** usuarios, componentes, ficha de equipo, formularios y vista del usuario común. Se harán con las mismas piezas para mantener el estilo.
- **Descartado:** Bootstrap, porque habría que modificar sus estilos para que se parecieran a nuestro diseño.

### D6. Alcance recortado

- **Fecha:** 29-12-2026
- **Dentro:** acceso, usuarios, equipos, incidencias, reparaciones, componentes y panel con contadores.
- **En reserva:** comparador básico entre reparar y sustituir, solo si se termina a tiempo el módulo de reparaciones.
- **Mejoras futuras:** códigos QR, alertas de mantenimiento y garantía, informes avanzados y pantalla de copias de seguridad.
- **Copias de seguridad:** se harán con un comando documetnado en el manual de instalación.

### D7. Una instalación por organización

- **Fecha:** 29-12-2026
- **Motivo:** cada organización tendrá su propia copia de la aplicación y su propia base de datos. Así sus datos no se mezclan y el desarrollo es más sencillo.
- **Cómo:** el código es el mismo; solo cambia el archivo `.env`, con los datos de conexión de cada una.
- **Descartado:** una única instalación compartida, porque habría que filtrar por organización en todas las consultas y un olvido mostraría datos de otra empresa. Si la app escalase mucho, habría que valorar cambiarlo a este modelo, porque mantener y actualizar cada copia sería costoso.

### D8. Reglas de funcionamiento

- **Fecha:** 29-12-2026
- El técnico solo puede asignarse incidencias a sí mismo. El administrador puede asignarlas a cualquier técnico.
- El técnico crea y edita equipos. Solo el administrador los da de baja o los elimina.
- Un equipo pasa a «En reparación» cuando lo hace una de sus incidencias, no cuando se registra la avería.

### D9. Prioridad de las incidencias

- **Fecha:** 29-12-2026
- **Motivo:** si la eligiera el usuario común, casi todo llegaría como urgente.
- **Cómo:** toda incidencia nueva empieza en «media» y la ajusta un técnico o el administrador.

### D10. Edición de reparaciones

- **Fecha:** 29-12-2026
- **Motivo:** cada técnico responde de su propio trabajo.
- **Cómo:** el técnico edita solo las reparaciones de las que es responsable. El administrador puede editar cualquiera.

### D11. Usuarios desactivados en lugar de borrados

- **Fecha:** 29-12-2026
- **Motivo:** si se borrara un usuario, se perdería quién registró o reparó cada cosa.
- **Cómo:** una cuenta desactivada no puede entrar, pero sus incidencias y reparaciones conservan el nombre.

### D12. Equipos cedidos en desuso

- **Fecha:** 29-12-2026
- **Motivo:** queremos dar una segunda vida al material que los clientes ya no usan, que es la idea principal de NOAR Reboot. En el documento inicial no indicamos específicamente esta funcionalidad.
- **Cómo:** el técnico registra el equipo como cedido, con quién lo entrega y la fecha. Queda «En desuso» hasta que se decide si vuelve a usarse o se aprovechan sus piezas. El inventario se puede filtrar por origen.
- **Piezas recuperadas:** al darlas de entrada se guarda de qué equipo salen. Las piezas iguales se cuentan juntas, así que no se sabe qué unidad concreta se usó en cada reparación.
- **Datos personales:** el técnico borra el disco antes de reutilizar el equipo o la pieza.
- **Descartado:** crear cuentas o una tabla de clientes, porque no necesitan entrar en la aplicación y basta con anotar su nombre.
