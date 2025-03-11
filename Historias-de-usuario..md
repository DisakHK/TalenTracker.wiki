## **Sprint 1: Base del desarrollo**

**HU 1: Completar formulario de registro**
Descripción: Como candidato, quiero completar un formulario de registro para crear mi perfil en la plataforma.

Condiciones de Aceptación:

Si el usuario no ingresa información en un campo obligatorio, el sistema debe mostrar una alerta: "Favor ingresar información válida en los campos obligatorios".

Al aceptar el mensaje, el formulario debe mantener los datos previamente ingresados y resaltar en rojo el primer campo obligatorio pendiente.

El formulario debe incluir campos básicos: nombre, correo electrónico, contraseña y tipo de usuario (candidato/empleador).

Responsables: Emanuel (diseño), Alejandro (implementación).

**HU 2: Responder preguntas de progressive profiling**
**Descripción: Como candidato, quiero responder preguntas de progressive profiling para que el sistema conozca mis preferencias futuras.**

Condiciones de Aceptación:

Las preguntas deben ser no invasivas y mostrarse de manera gradual (máximo 3 preguntas por sesión).

El sistema debe guardar las respuestas automáticamente, incluso si el usuario no completa todas las preguntas.

Si el usuario no responde una pregunta obligatoria, el sistema debe mostrar una alerta: "Esta pregunta es obligatoria para continuar".

Responsables: Jean (diseño de preguntas), Daniel (implementación).

**HU 3: Subir currículum actualizado**
**Descripción: Como candidato, quiero subir mi currículum actualizado para que los empleadores puedan ver mi experiencia.**

Condiciones de Aceptación:

El sistema debe aceptar archivos en formato PDF o DOCX.

Si el archivo no es válido, el sistema debe mostrar una alerta: "Formato de archivo no válido. Suba un archivo PDF o DOCX".

El sistema debe permitir la actualización del currículum en cualquier momento.

Responsables: Alejandro (implementación), Emanuel (diseño de interfaz).

**HU NF 4: Almacenar datos de candidatos en base de datos de grafos**
Descripción: Como administrador, quiero que el sistema almacene los datos de los candidatos en una base de datos de grafos para modelar relaciones complejas.

Condiciones de Aceptación:

La base de datos debe estar configurada para almacenar nodos de candidatos, vacantes, habilidades e industrias.

Las consultas básicas (ej.: "Obtener todas las habilidades de un candidato") deben ejecutarse en menos de 2 segundos.

La base de datos debe estar integrada con el backend del sistema.

Responsables: Jean (base de datos), Daniel (integración).

**HU 5: Ver barra de progreso de perfil**
Descripción: Como candidato, quiero ver una barra de progreso que indique cuánto he completado mi perfil.

Condiciones de Aceptación:

La barra de progreso debe actualizarse en tiempo real a medida que el usuario completa secciones del perfil.

Si el perfil está incompleto, el sistema debe mostrar un mensaje: "Completa tu perfil para mejorar tus recomendaciones".

La barra de progreso debe ser visible en la página de perfil del usuario.

Responsables: Emanuel (diseño), Alejandro (implementación).

## **Sprint 2: Exploración, Aplicación y Gestión de Vacantes**
**HU 6: Buscar vacantes por filtros**
Descripción: Como candidato, quiero buscar vacantes por filtros (industria, ubicación, modalidad) para encontrar oportunidades relevantes.

Condiciones de Aceptación:

Los filtros deben incluir opciones predefinidas (ej.: "Tecnología", "Remoto", "Medellín").

Si no se encuentran vacantes con los filtros seleccionados, el sistema debe mostrar un mensaje: "No se encontraron vacantes con los criterios seleccionados".

Los resultados deben cargarse en menos de 3 segundos.

Responsables: Emanuel (diseño), Alejandro (implementación).

**HU 7: Dar "likes" a vacantes sugeridas**
Descripción: Como candidato, quiero dar "likes" a vacantes sugeridas para que el sistema aprenda mis preferencias.

Condiciones de Aceptación:

Cada "like" debe almacenarse en la base de datos de grafos como una relación entre el candidato y la vacante.

El sistema debe mostrar un mensaje de confirmación: "Vacante guardada en tus favoritos".

Los "likes" deben ser accesibles desde una sección de "Favoritos".

Responsables: Daniel (implementación), Jean (base de datos).

**HU 8: Aplicar a vacantes**
Descripción: Como candidato, quiero aplicar a una vacante directamente desde la plataforma.

Condiciones de Aceptación:

El botón de "Aplicar" debe estar visible en cada vacante.

Si el usuario no ha completado su perfil, el sistema debe mostrar una alerta: "Completa tu perfil para aplicar a esta vacante".

Después de aplicar, el sistema debe mostrar un mensaje de confirmación: "Postulación exitosa".

Responsables: Alejandro (implementación), Emanuel (diseño).

**HU 9: Publicar vacantes**
Descripción: Como empleador, quiero publicar una nueva vacante para atraer candidatos.

Condiciones de Aceptación:

El formulario de publicación debe incluir campos obligatorios: título, descripción, ubicación y habilidades requeridas.

Si algún campo obligatorio está vacío, el sistema debe mostrar una alerta: "Complete los campos obligatorios para publicar la vacante".

La vacante debe estar visible en la plataforma inmediatamente después de su publicación.

Responsables: Alejandro (implementación), Emanuel (diseño).

**HU 10: Editar detalles de vacantes**
Descripción: Como empleador, quiero editar los detalles de una vacante existente.

Condiciones de Aceptación:

El empleador debe poder acceder a una opción de "Editar" en cada vacante publicada.

Los cambios deben guardarse automáticamente al hacer clic en "Guardar".

Si se deja un campo obligatorio vacío, el sistema debe mostrar una alerta: "Complete los campos obligatorios para guardar los cambios".

Responsables: Alejandro (implementación), Emanuel (diseño).

## **Sprint 3: Personalización, Reportes y Optimización**
**HU 11: Recibir notificaciones de vacantes recomendadas**
Descripción: Como candidato, quiero recibir notificaciones de vacantes recomendadas basadas en mis preferencias.

Condiciones de Aceptación:

Las notificaciones deben enviarse por correo electrónico y mostrarse en la plataforma.

Las recomendaciones deben basarse en las respuestas del progressive profiling y los "likes" dados.

El usuario debe poder desactivar las notificaciones en cualquier momento.

Responsables: Daniel (algoritmo de recomendación), Emanuel (diseño de notificaciones).

**HU 12: Ver historial de postulaciones**
Descripción: Como candidato, quiero ver un historial de mis postulaciones para revisar mi actividad.

Condiciones de Aceptación:

El historial debe incluir: nombre de la vacante, fecha de postulación y estado (ej.: "En revisión").

Si no hay postulaciones, el sistema debe mostrar un mensaje: "Aún no has aplicado a ninguna vacante".

El historial debe ser accesible desde el perfil del usuario.

Responsables: Alejandro (implementación), Emanuel (diseño).

**HU NF 13: Generar reportes de engagement**
Descripción: Como administrador, quiero generar reportes de engagement para monitorear la actividad de los usuarios.

Condiciones de Aceptación:

Los reportes deben incluir métricas como: número de candidatos registrados, vacantes publicadas y "likes" dados.

Los reportes deben generarse en formato PDF y estar disponibles para descarga.

El sistema debe permitir filtrar los reportes por fecha.

Responsables: Jean (base de datos), Alejandro (implementación).

**HU 14: Recibir recomendaciones de candidatos ideales**
Descripción: Como empleador, quiero recibir recomendaciones de candidatos ideales para mis vacantes.

Condiciones de Aceptación:

Las recomendaciones deben basarse en las habilidades y preferencias de los candidatos.

El sistema debe mostrar un máximo de 5 candidatos por vacante.

Si no hay candidatos ideales, el sistema debe mostrar un mensaje: "No se encontraron candidatos que coincidan con los requisitos".

Responsables: Daniel (algoritmo de recomendación), Jean (base de datos).

**HU 15: Configurar preferencias de empleo**
Descripción: Como candidato, quiero configurar mis preferencias de empleo (remoto, presencial, etc.) para recibir recomendaciones más personalizadas.

Condiciones de Aceptación:

Las preferencias deben guardarse automáticamente al hacer clic en "Guardar".

Si el usuario no selecciona ninguna preferencia, el sistema debe mostrar una alerta: "Selecciona al menos una preferencia para guardar".

Las preferencias deben reflejarse en las recomendaciones de vacantes.

Responsables: Emanuel (diseño), Alejandro (implementación).

**HU NF 16: Monitorear actividad de usuarios en tiempo real**
Descripción: Como administrador, quiero monitorear la actividad de los usuarios en tiempo real.

Condiciones de Aceptación:

El sistema debe mostrar métricas como: número de usuarios activos, vacantes publicadas y postulaciones realizadas.

Las métricas deben actualizarse en tiempo real.

El administrador debe poder acceder a un panel de control con estas métricas.

Responsables: Jean (base de datos), Daniel (implementación).

**HU 17: Ver lista de vacantes favoritas**
Descripción: Como candidato, quiero ver una lista de vacantes que he guardado como favoritas.

Condiciones de Aceptación:

La lista debe incluir: nombre de la vacante, empresa y fecha en que se guardó.

Si no hay vacantes guardadas, el sistema debe mostrar un mensaje: "Aún no has guardado ninguna vacante".

El usuario debe poder eliminar vacantes de la lista de favoritos.

Responsables: Emanuel (diseño), Alejandro (implementación).

**HU 18: Ver resumen de postulaciones recibidas**
Descripción: Como empleador, quiero ver un resumen de las postulaciones recibidas para cada vacante.

Condiciones de Aceptación:

El resumen debe incluir: número de postulaciones, candidatos recomendados y estado de la vacante (ej.: "Abierta").

Si no hay postulaciones, el sistema debe mostrar un mensaje: "Aún no has recibido postulaciones".

El empleador debe poder filtrar las postulaciones por fecha o estado.

Responsables: Alejandro (implementación), Emanuel (diseño).

**HU NF 19: Resolver problemas técnicos reportados**
Descripción: Como administrador, quiero resolver problemas técnicos reportados por los usuarios.

Condiciones de Aceptación:

El sistema debe permitir a los usuarios reportar problemas mediante un formulario.

Los problemas reportados deben almacenarse en una base de datos y asignarse a un administrador.

El administrador debe poder marcar los problemas como "Resueltos" o "En progreso".

Responsables: Jean (base de datos), Alejandro (implementación).

**HU 20: Recibir resumen semanal de vacantes recomendadas**
Descripción: Como candidato, quiero recibir un resumen semanal de vacantes recomendadas por correo electrónico.

Condiciones de Aceptación:

El resumen debe incluir hasta 5 vacantes recomendadas basadas en mis preferencias.

El usuario debe poder desactivar el resumen semanal en cualquier momento.

Si no hay vacantes recomendadas, el correo debe mostrar un mensaje: "No hay nuevas recomendaciones esta semana".

Responsables: Daniel (algoritmo de recomendación), Emanuel (diseño de correos).