# Plantilla de bitacora de correccion

Nombre del estudiante: [Tu nombre]
Fecha: 19/05/2026
Grupo: [Tu grupo]
Proyecto: Lumina Rooftop Bar

| N. | Archivo | Error encontrado | Diagnostico o causa probable | Correccion aplicada | Prueba realizada | Resultado |
|---:|---|---|---|---|---|---|
| 1 | `index.html` | El enlace del menu a Reservas apuntaba a `#reservass`. | El valor del `href` no coincidía con el `id` real de la seccion. | Cambiar `#reservass` por `#reservas`. | Hacer clic en el menu y verificar que la pagina baje a la seccion correcta. | El ancla funciono correctamente. |
| 2 | `index.html` | La clase del bloque principal estaba escrita como `hero__contnet`. | Error de escritura en el nombre de la clase, por eso no coincidia con CSS. | Renombrar la clase a `hero__content`. | Revisar el hero en el navegador y confirmar que el contenido toma el estilo esperado. | El hero quedo alineado y con estilo correcto. |
| 3 | `index.html` y `css/styles.css` | La seccion de carta tenia un identificador distinto al que usaban los enlaces. | Diferencia entre el identificador usado en HTML y el destino de los enlaces. | Cambiar el `id` a `menu`. | Probar el boton "Ver carta" y el enlace "Carta" del menu. | La navegacion interna quedo sincronizada. |
| 4 | `css/styles.css` | El hover del menu usaba `var(--accent-gold)`, pero esa variable no existia. | Variable CSS mal escrita o no declarada en `:root`. | Reemplazarla por `var(--gold)` o definir una variable valida. | Pasar el cursor por los enlaces y revisar el color aplicado. | El color de hover aparecio sin errores. |
| 5 | `css/styles.css` | La tarjeta principal de menu estaba definida como `.drink-cardd`. | Selector mal escrito, por eso no afectaba a los elementos `.drink-card`. | Corregir a `.drink-card`. | Inspeccionar una tarjeta y comprobar que recibe fondo, borde y sombra. | Las tarjetas recuperaron su estilo visual. |
| 6 | `css/styles.css` | El bloque responsive estaba escrito como `@media (max-widh: 820px)`. | Error ortografico en la regla media, por eso el navegador la ignoraba. | Cambiar a `@media (max-width: 820px)`. | Reducir el ancho de la ventana y verificar el cambio a una sola columna. | El diseno responsive empezo a funcionar. |
| 7 | `js/app.js` | Los filtros no funcionaban porque el script buscaba `.filter-chip` y el HTML usaba `.filtro-chip`. | Falta de coincidencia entre selector JavaScript y clase HTML. | Cambiar el selector a `.filtro-chip`. | Hacer clic en cada filtro y revisar si se muestran u ocultan las tarjetas. | Los filtros respondieron correctamente. |
| 8 | `js/app.js` | El formulario podia producir errores si algun selector no encontraba el elemento esperado. | Riesgo de `null` al consultar elementos del DOM con un selector incorrecto. | Verificar que los `id` del formulario coincidan con los selectores y mantener la validacion dentro del bloque `if (form && message)`. | Enviar el formulario con datos validos e invalidos para confirmar mensajes de error y exito. | El formulario quedo validando y mostrando confirmacion. |

## Reflexion final

1. ¿Que error fue mas dificil de corregir?

Respuesta: El mas dificil fue el de los filtros, porque no mostraba un error obvio en pantalla y parecia que todo estaba bien. El problema real era solo una diferencia pequena entre el nombre de la clase en HTML y el selector en JavaScript.

2. ¿Que aprendiste al revisar la consola del navegador?

Respuesta: Aprendi que la consola ayuda a ubicar la causa del problema mucho mas rapido, porque muestra si un selector no encontro un elemento, si una ruta esta mal escrita o si una variable no existe.

3. ¿Que harias diferente en un proximo proyecto?

Respuesta: Revisaria los nombres de clases, ids y rutas desde el inicio, probando cada parte a medida que avanzo. Tambien documentaria los errores desde el primer momento para no repetirlos al final del proyecto.
