# Corazón de Bruja · Ambientaciones del panel de chismes

[Abrir el buzón](https://sybilla-prog.github.io/panel-de-chismes/) · [Ver la versión para el hilo](https://sybilla-prog.github.io/panel-de-chismes/?hilo) · [Entrar en Redacción](https://lechuza-de-avada.cladgull8.chatgpt.site/redaccion)

**Navidad** es la primera ambientación, en modo **Manual**. Se mantiene hasta que Dirección guarde otra elección, incluso al terminar las fiestas.

## Cambiar el tema

1. Entra en **Redacción** con el acceso de **Dirección**. El botón **Ambientación** aparece junto a **Equipo**. Las claves de reportero mantienen sus permisos habituales.
2. Pulsa **Ambientación**. Arriba verás el tema y el modo en uso.
3. En **Manual**, elige una tarjeta para ver sus colores y adornos. Con **Original** puedes recuperar el diseño nocturno sin motivos estacionales. En **Automático**, consulta qué tema toca hoy y cuándo cambiará.
4. Pulsa **Guardar** para compartir tu elección o **Cancelar** para salir sin cambios. Si otra sesión se ha adelantado, revisa su elección antes de volver a guardar.

La vista previa es privada. Al guardar, la redacción, el buzón y el hilo comparten la misma ambientación. Las pestañas visibles consultan los cambios cada 15 segundos y las demás al volver a abrirlas. Si ya tienes el panel incrustado, puedes conservar el código del mensaje de Foroactivo.

## Calendario automático

El servidor usa la hora de Madrid y las estaciones del hemisferio norte. Las fechas incluyen ambos extremos. El tema cambia al empezar el día, aunque quien lea el panel se encuentre en otro huso horario.

| Ambientación | Cuándo se muestra | Motivo |
| --- | --- | --- |
| Navidad | Del 1 de diciembre al 6 de enero | Abeto y bolas rojas y doradas |
| San Valentín | Del 1 al 14 de febrero | Corazón de rubí |
| Primavera | Del 1 de marzo al 31 de mayo | Flores |
| Verano | Del 1 de junio al 31 de agosto | Sol |
| Otoño | Del 1 de septiembre al 14 de octubre y del 1 al 30 de noviembre | Hojas cobrizas |
| Halloween | Del 15 al 31 de octubre | Calabaza |
| Original | Del 7 al 31 de enero y del 15 al último día de febrero | Destellos dorados |

Halloween tiene prioridad durante la segunda mitad de octubre. El 1 de noviembre vuelve el otoño. Los cambios de fecha no alteran la última selección manual.

## Cómo funciona

La cabecera, los controles de envío y búsqueda y la estructura de las fichas se conservan. Los adornos estáticos se ajustan al espacio libre junto al título y en el separador. No interceptan pulsaciones. Las imágenes y los estilos viajan en la misma página, sin dependencias externas nuevas.

El servidor guarda una sola configuración compartida en la tabla independiente `ambientacion`. Solo la crea si aún no existe. Cada guardado comprueba el rol de Dirección y la versión de la elección. La lectura del tablón ya incluye el tema vigente, así que los cambios visuales se aplican sin reconstruir el listado ni borrar borradores. Los chismes, los historiales y los accesos del equipo siguen en sus tablas anteriores.

## Mantenimiento para futuras ediciones

El repositorio de GitHub Pages contiene la página pública compilada. El proyecto fuente de Sites mantiene la lógica, los estilos y las pruebas.

1. Añade al catálogo de `src/temas.mjs` un identificador estable en minúsculas, el nombre, la paleta y las fechas. Sigue el formato numérico mes y día de los temas existentes. Un inicio mayor que el final indica que el período cruza el año. Usa `especial` para dar prioridad a una fiesta sobre una estación y evita solapar dos fiestas.
2. Añade a `src/ornamentos.mjs` una ilustración de esquina y una joya para el separador con ese identificador. El proceso de compilación comprueba los colores y las ilustraciones. El selector y su calendario se generan a partir del catálogo.
3. Actualiza los casos de `tests/calendario.mjs` y la lista de temas en `tests/probar-temas.mjs`. Con Node.js 24, ejecuta `npm test` desde el proyecto fuente. Las pruebas usan bases temporales en memoria.
4. Comprueba el selector, la navegación con teclado, la vista móvil, la lectura desde el hilo y la sincronización entre dos sesiones. Publica primero el servicio de Sites. Genera el archivo estático con `node build.mjs https://lechuza-de-avada.cladgull8.chatgpt.site index.html` y actualiza el `index.html` de GitHub Pages junto con esta guía.

Para volver al diseño habitual basta con elegir **Manual → Original → Guardar**. No hace falta volver a desplegar la página ni editar el foro.
