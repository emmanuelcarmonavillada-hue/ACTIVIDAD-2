# Cuestionario de la actividad

Responde con tus propias palabras. Puedes apoyarte en el proyecto, la consola del navegador y tu bitacora de correccion.

## Parte 1: Reconocimiento de errores

1. ¿Qué errores visuales identificaste al abrir por primera vez el sitio web?

Respuesta: Se notaba que algunas secciones no estaban alineadas como debian, que el menu no llevaba bien a todas las partes del sitio y que el diseño responsive no se adaptaba correctamente en pantallas pequenas. Tambien habia elementos que no tomaban el estilo esperado por errores de nombre en las clases.

2. ¿Qué errores aparecieron en la consola del navegador?

Respuesta: Los fallos mas importantes estaban relacionados con elementos que JavaScript no encontraba porque los selectores no coincidian con el HTML. En particular, los filtros y el formulario dependian de nombres exactos en clases e ids, por lo que cualquier diferencia podia generar errores o dejar funciones sin ejecutarse.

3. ¿Qué diferencia hay entre un error de HTML, un error de CSS y un error de JavaScript?

Respuesta: Un error de HTML afecta la estructura y la organizacion del contenido. Un error de CSS afecta la apariencia visual, como colores, tamanos, distribucion y responsive. Un error de JavaScript afecta el comportamiento del sitio, por ejemplo menus, filtros, validaciones o mensajes dinamicos.

4. ¿Por qué una imagen puede no cargar aunque el archivo exista dentro del proyecto?

Respuesta: Porque la ruta escrita en el `src` puede estar mal, el nombre del archivo puede tener una letra distinta, puede haber un problema de mayusculas y minusculas o la carpeta puede no coincidir con la que realmente contiene la imagen. Aunque el archivo exista, si la direccion no es exacta el navegador no lo encuentra.

5. ¿Qué puede pasar si el nombre de una clase en HTML no coincide con el selector escrito en CSS?

Respuesta: El estilo no se aplica, porque CSS solo funciona si el selector coincide exactamente con la clase del HTML. En este proyecto eso paso con errores de escritura como `hero__contnet` en HTML frente a `hero__content` en CSS, lo que impidio que esa parte se viera como se esperaba.

## Parte 2: Diagnóstico técnico

6. ¿Qué herramienta del navegador usaste para revisar los errores?

Respuesta: Use las herramientas de desarrollador del navegador, especialmente la pestaña **Console** para revisar mensajes de error y **Elements** para verificar clases, ids, rutas y estilos aplicados.

7. ¿Cómo verificaste si una ruta de imagen, CSS o JavaScript estaba bien escrita?

Respuesta: Compare la ruta escrita en el codigo con la estructura real de carpetas del proyecto. Tambien revise si el archivo existia exactamente con el mismo nombre y extension, porque un cambio pequeno en la ruta puede hacer que el recurso no cargue.

8. ¿Cómo comprobaste si los estilos CSS se estaban aplicando correctamente?

Respuesta: Inspeccione los elementos en el navegador y revise si las reglas aparecian en la pestaña de estilos. Si una regla no aparecia o estaba tachada, significaba que no se estaba aplicando correctamente o que el selector no coincidía con el HTML.

9. ¿Qué significa que JavaScript devuelva un error relacionado con `null`?

Respuesta: Significa que JavaScript busco un elemento en el DOM y no lo encontro, por lo que la variable quedo en `null`. Si despues se intenta usar ese valor como si fuera un elemento real, aparece el error. Esto suele pasar por un `id`, una clase o un selector mal escrito.

10. ¿Por qué es importante revisar los identificadores `id`, las clases y los atributos `data-*`?

Respuesta: Porque son la base de la conexion entre HTML, CSS y JavaScript. Los `id` permiten ubicar elementos exactos, las clases aplican estilos y los `data-*` ayudan a guardar informacion para filtros o acciones dinamicas. Si no coinciden, el sitio deja de comportarse como debe.

## Parte 3: Corrección y pruebas

11. Describe tres errores que corregiste y explica cómo los solucionaste.

Respuesta: Corrigi la clase `hero__contnet` por `hero__content` para que el contenido principal tomara el estilo correcto. Tambien corriji la coincidencia entre los botones de filtro y el JavaScript, porque en el HTML se usaba `.filtro-chip` y el script buscaba `.filter-chip`. Por ultimo, arregle el error del responsive `@media (max-widh: 820px)` cambiandolo por `max-width`, para que el sitio respondiera bien en pantallas pequenas.

12. ¿Qué pruebas realizaste después de corregir el código?

Respuesta: Probar la navegacion interna, hacer clic en los filtros de la carta, enviar el formulario con datos validos e invalidos y revisar el comportamiento en pantalla pequena. Tambien verifique que la consola no mostrara errores criticos despues de los cambios.

13. ¿Cómo verificaste que el formulario de reservas funcionaba correctamente?

Respuesta: Envie varias pruebas al formulario, primero con campos vacios y luego con datos correctos. Comprobe que saliera un mensaje de error cuando faltaban datos o el correo era invalido, y que apareciera el mensaje de confirmacion cuando la informacion era valida.

14. ¿Qué comprobaste en la versión responsive o en pantalla pequeña?

Respuesta: Verifique que el menu se pudiera abrir, que las secciones se acomodaran en una sola columna, que las tarjetas no se desbordaran y que el contenido siguiera siendo legible. Tambien revise que el formulario y los botones siguieran siendo usables en una pantalla menor.

15. ¿Qué evidencia demuestra que el sitio quedó funcionando mejor que al inicio?

Respuesta: La evidencia es que despues de corregir el codigo la pagina se ve mas ordenada, los filtros responden, el formulario confirma reservas y el responsive funciona correctamente. Ademas, la consola deja de mostrar los problemas que aparecian al principio y las capturas de antes y despues muestran la mejora.

## Parte 4: Reflexión

16. ¿Cuál fue el error más difícil de encontrar? ¿Por qué?

Respuesta: El mas dificil fue el de los filtros, porque no generaba un fallo muy visible sino que simplemente no respondia al hacer clic. Ese tipo de error cuesta mas encontrar porque el problema no esta en la logica principal, sino en una diferencia pequena entre nombres de clases y selectores.

17. ¿Qué aprendiste sobre la relación entre HTML, CSS y JavaScript?

Respuesta: Aprendi que HTML define la estructura, CSS define la apariencia y JavaScript controla la interaccion. Si uno de los tres tiene un nombre mal escrito o una referencia incorrecta, los otros dos pueden dejar de funcionar como se espera.

18. ¿Por qué es importante documentar los errores y soluciones?

Respuesta: Porque documentar ayuda a recordar que paso, como se detecto el problema y cual fue la solucion. Tambien sirve como evidencia del proceso y como guia para evitar repetir el mismo error en proyectos futuros.

19. ¿Qué buenas prácticas aplicarías en tu próximo proyecto web?

Respuesta: Revisaria con mas cuidado los nombres de clases e ids, haria pruebas frecuentes mientras avanzo, validaria rutas de archivos y usaría la consola del navegador desde el inicio. Tambien mantendria orden entre estructura, estilos y logica para detectar errores mas rapido.

20. ¿Cómo puede ayudarte esta actividad cuando desarrolles un proyecto real?

Respuesta: Me ayuda a trabajar de forma mas organizada, a revisar problemas sin adivinar y a corregir de manera tecnica y ordenada. En un proyecto real eso ahorra tiempo, reduce errores y mejora la calidad final del sitio.
