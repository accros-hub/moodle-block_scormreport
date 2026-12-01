# Course Report 1.12.9-v177 — Notas de la versión

Esta versión reúne el mantenimiento y las mejoras de compatibilidad de MMRT-293 acumuladas desde la v1.12.8-v174:

- Conserva el historial de notificaciones en las copias de seguridad de cursos y restaura cada notificación utilizando el mapeo de usuarios de Moodle.
- Mejora la escalabilidad de los informes mediante el procesamiento progresivo de los registros históricos de actividad y limita las consultas de inicio de sesión de tutores.
- Añade una búsqueda libre accesible en las filas visibles de los informes. Ignora mayúsculas y tildes, trata literalmente los caracteres especiales y se combina con los filtros existentes.
- Respeta el idioma efectivo de Moodle en la ordenación y las fechas mostradas, y corrige la inicialización de JavaScript en las vistas de detalle filtradas.
- Presenta el panel de cumplimiento y el formulario de recordatorios mediante plantillas Mustache de Moodle, traslada las interacciones del formulario al módulo AMD y utiliza la carga automática de clases de Moodle para la clase de licencias.
- Aplica la nomenclatura Frankenstyle a las funciones auxiliares del plugin, incorpora la cabecera GPL requerida en el paginador PDF y mejora el mensaje de confirmación de solicitud de prueba gratuita.
- Sustituye las variantes obsoletas de las insignias Bootstrap por utilidades de fondo compatibles, manteniendo los colores y el contraste de los estados, también en Moodle 5.3.
- Mantiene el modelo comercial vigente: la prueba gratuita dura 30 días desde la emisión de la licencia. La compatibilidad declarada sigue siendo Moodle 5.0–5.3.
