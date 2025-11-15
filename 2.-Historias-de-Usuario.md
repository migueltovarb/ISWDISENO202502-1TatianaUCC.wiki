## HU001 – Registro e inicio de sesión.
Como estudiante o administrador, quiero registrarme e iniciar sesión con mis credenciales, para acceder al sistema según mi rol.
### Criterios de aceptación:
* sistema muestra un formulario con campos: usuario, correo institucional y contraseña.
Todos los campos son obligatorios.
* El correo debe tener formato válido institucional.
* El sistema verifica que el usuario no esté registrado previamente.
* Si el usuario existe, devuelve mensaje: “Usuario ya registrado”.
* No debe permitir acceso con credenciales incorrectas.
* El usuario puede cerrar sesión en cualquier momento.
* Las contraseñas se almacenan cifradas (RNF04).
* Devuelve mensaje confirmando inicio de sesión exitoso.

## HU002 – Administración de usuarios
Como administrador, quiero registrar, modificar o eliminar usuarios, para mantener actualizada la base de datos.
### Criterios de aceptación:
* Solo el administrador puede acceder a esta funcionalidad.
* El sistema muestra una lista con todos los usuarios registrados.
* Permite agregar, editar o eliminar usuarios.
* Los cambios se guardan automáticamente en la base de datos.
* El sistema valida que los datos modificados no estén duplicados.
* Devuelve mensaje confirmando la acción realizada.
## HU003 – Historial del usuario
Como estudiante, quiero ver mi historial de préstamos y sanciones, para conocer mis actividades pasadas.
### Criterios de aceptación:
* El sistema muestra una tabla con los préstamos realizados.
* Cada registro incluye equipo, fecha de préstamo y fecha de devolución.
* Si existen sanciones, se muestran con su motivo y duración.
* La información debe actualizarse automáticamente tras cada préstamo o sanción.
* El usuario puede filtrar por rango de fechas.
## HU004 – Gestión de equipos deportivos
Como administrador, quiero registrar, modificar y eliminar equipos deportivos, para mantener actualizada la lista de equipos.
### Criterios de aceptación:
* El sistema muestra un formulario con campos: código, nombre, descripción, estado y cantidad.
* Todos los campos son obligatorios.
* El código debe ser único.
* No se deben permitir códigos duplicados.
* Los cambios se reflejan inmediatamente en la base de datos.
* Devuelve mensaje confirmando la acción realizada.
## HU005 – Consulta y control de disponibilidad
Como estudiante, quiero consultar los equipos disponibles, para saber cuáles puedo reservar o solicitar.
### Criterios de aceptación:
* El sistema muestra una lista de equipos con su estado y cantidad disponible.
* Solo se muestran los equipos con cantidad mayor a cero.
* La disponibilidad se actualiza en tiempo real tras cada préstamo o devolución.
* Devuelve mensaje JSON con los equipos disponibles.
## HU006 – Reserva anticipada de equipos
Como estudiante, quiero reservar equipos con anticipación, para asegurar su disponibilidad en la fecha que los necesito.
### Criterios de aceptación:
* El sistema muestra los equipos disponibles para reservar.
* No debe permitir reservar equipos no disponibles.
* El estudiante selecciona fecha y hora de retiro.
* El sistema confirma la reserva mediante mensaje.
* La reserva queda registrada en la base de datos con estado “pendiente”.
## HU007 – Registro de préstamos
Como encargado, quiero registrar los préstamos realizados, para tener control de los equipos entregados.
### Criterios de aceptacion: 
* El sistema permite seleccionar el estudiante y el equipo prestado.
* Se registra fecha, hora y responsable del préstamo.
* El estado del equipo cambia automáticamente a “prestado”.
* Los datos se guardan correctamente en la base de datos.
* Devuelve mensaje confirmando el préstamo exitoso.
## HU008 – Registro de devoluciones
Como encargado, quiero registrar la devolución de equipos, para mantener actualizado el inventario.
### Criterios de aceptación:
* El sistema muestra los préstamos activos.
* El encargado selecciona el préstamo a devolver.
* Se registra fecha y hora de devolución.
* El estado del equipo cambia a “disponible”.
* Devuelve mensaje confirmando devolución exitosa.
## HU009 – Cancelación de reservas
Como estudiante, quiero cancelar mi reserva antes del retiro, para liberar el equipo y evitar sanciones.
### Criterios de aceptación:
* Solo se puede cancelar si el equipo no ha sido retirado.
* El sistema cambia el estado de la reserva a “cancelada”.
* El equipo vuelve a estar disponible automáticamente.
* Devuelve mensaje JSON confirmando la cancelación.
## HU010 – Notificaciones de devolución y sanciones
Como estudiante, quiero recibir notificaciones de devolución y sanciones, para evitar retrasos o suspensiones.
### Criterios de aceptación:
* El sistema envía notificaciones por correo o mensaje interno.
* Debe enviar recordatorio antes de la fecha límite de devolución.
* Debe notificar al estudiante y al encargado cuando se aplique una sanción.
## HU011 – Gestión de sanciones
Como administrador, quiero registrar y aplicar sanciones por retrasos, para mantener el cumplimiento de las normas.
### Criterios de aceptación:
* El sistema detecta automáticamente retrasos en devoluciones.
* Aplica sanciones según el reglamento establecido.
* Registra la sanción con fecha, motivo y duración.
* Devuelve mensaje confirmando la sanción aplicada.
## HU012 – Generación de reportes
Como administrador, quiero generar reportes de préstamos, reservas y sanciones, para analizar la gestión del sistema.
### Criterios de aceptación:
* El sistema permite generar reportes por rango de fechas o tipo de registro.
* Muestra la información en formato tabla.
* Permite exportar los reportes en PDF o Excel.
* Devuelve mensaje confirmando la generación del reporte.
