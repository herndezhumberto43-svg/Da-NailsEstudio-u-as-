# DA NailsStudio · página web (muestra)

Página de una sola pantalla para la estética de uñas: portada, vista breve de fotos con galería completa aparte, reseñas, agenda de citas y ubicación.

Abrir `index.html` en el navegador. No necesita instalación.

## Para la versión final

Todos los datos del negocio están en el bloque `NEGOCIO` al inicio del `<script>` en `index.html`:

- `telefono`, `calificacion`, `totalResenas`
- `mapsUrl` (Cómo llegar) y `resenaUrl` (Escribir una reseña)
- `horario` (por día, 0 = domingo)
- `fotos` (ya tiene 4 trabajos en `img/trabajo-1..4.jpg`; agregar más ahí) y `resenas` (las mejores de Google Maps)

Ya están capturados el nombre, la dirección (C. 22 #122, Nora Quintana, Mérida) y el enlace a la ficha de Maps.

Lo que esté vacío aparece como "Por confirmar" o como un espacio reservado.

En esta muestra están **deshabilitados** a propósito: Enviar cita, Cómo llegar, Llamar y Dejar reseña (muestran el aviso "disponible en la versión final"). La agenda usa un horario de ejemplo y simula horarios ya ocupados; en la versión final la disponibilidad debe venir de un servidor compartido para que una cita apartada desaparezca para todos.
