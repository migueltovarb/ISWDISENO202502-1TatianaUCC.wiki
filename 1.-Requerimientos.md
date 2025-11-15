##  Aplicación para Préstamo de Equipos Deportivos
El área deportiva requiere una app para prestar y devolver equipos deportivos. El sistema debe permitir a los estudiantes reservar con anticipación, consultar disponibilidad, y notificar retrasos o sanciones si no devuelven los artículos a tiempo.
Levantamiento de requerimientos.
## Requerimientos funcionales.
1.	**RF001 - Registro e inicio de sesión:**
El sistema debe permitir el registro e inicio de sesión de usuarios con sus credenciales.

2.	**RF002 – Administrador de usuarios:**
El sistema debe permitir que el administrador registre, modifique o elimine usuarios.

3.	**RF003 – Historial del usuario:**
El sistema debe mostrar el historial de préstamos y sanciones de cada usuario.

4.	**RF004 – Gestión de equipos deportivos:**
El sistema debe permitir al administrador registrar, modificar y eliminar equipos deportivos, definiendo su código único, nombre, descripción, estado y cantidad disponible.

5.	**RF005 –Consulta y control de disponibilidad:**
El sistema debe permitir consultar los equipos disponibles y bloquear la reserva de los que no estén disponibles o ya estén prestados

6.	**RF006 – Reserva anticipada de equipos:**
El sistema debe permitir a los estudiantes realizar reservas anticipadas de equipos.

7.	**RF007 – Registro de préstamos:**
El sistema debe registrar los préstamos (fecha, hora, equipo, responsable) y devoluciones de equipos, actualizando las fechas, responsables y estados correspondientes.

8.	**RF008 – Registro de préstamos y devoluciones:**
El sistema debe permitir registrar la devolución del equipo y actualizar su estado.

9.	**RF009 – Cancelación de reservas:**
El sistema debe permitir la cancelación de reservas antes del retiro del equipo.

10.	**RF010 – Notificaciones de devolución y sanciones:**
El sistema debe enviar notificaciones automáticas sobre fechas de devolución y sanciones aplicadas, notificando al estudiante y al encargado.

11.	**RF011 – Gestión de sanciones:**
El sistema debe registrar retrasos y aplicar sanciones según las políticas definidas.

12.	**RF012 – Generación de reportes:**
El sistema debe generar reportes de préstamos activos, reservas y sanciones.

## Requerimientos no funcionales. 
1.	**RNF01 – Disponibilidad:**
El sistema debe estar disponible las 24 horas del día, los 7 días de la semana.

2.	**RNF02 – Rendimiento / Latencia:**
Las consultas y reservas deben procesarse en menos de 5 segundos.

3.	**RNF03 – Seguridad / Autenticación:**
Los usuarios deben autenticarse con credenciales institucionales seguras.

4.	**RNF04 – Seguridad / Almacenamiento:**
La información sensible (como contraseñas) debe almacenarse de forma cifrada para garantizar la seguridad de los usuarios.

5.	**RNF05 – Usabilidad:**
La interfaz debe ser intuitiva, con diseño adaptable a dispositivos móviles.

6.	**RNF06 – Usabilidad / Interacción:**
El sistema debe mostrar mensajes claros de confirmación y error.

7.	**RNF07 – Mantenibilidad / Escalabilidad:**
El sistema debe permitir agregar nuevos tipos de equipos sin modificar el código principal.

8.	**RNF08 – Escalabilidad / Rendimiento:**
El sistema debe ser escalable para soportar hasta 1000 usuarios concurrentes.
