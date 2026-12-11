# Atlas celular · Medicina · Revisión ampliada

Sitio estático en HTML, CSS y JavaScript para exponer y estudiar el trabajo de ciclo celular. Incluye **26 temas, 105 etapas y 15 preguntas de cuatro opciones**.

## Lo que cambió

- El temario del Word tiene correspondencia explícita en **Mapa del Word**.
- Se añaden fundamentos, mecanismos de regulación, Rb–E2F, inhibidores de CDK, categorías de genes relacionados con cáncer y las cinco subfases de profase I, según las fuentes indicadas.
- La meiosis II distingue profase, metafase, anafase y telofase/citocinesis.
- El atlas eucariota tiene **11 pasos de identificación**. Cada paso incorpora estructuras; al retroceder desaparecen las que aún no corresponden. El orden es didáctico y no implica que los orgánulos se formen en ese orden.
- Las reconstrucciones usan cortes para identificar membranas, crestas mitocondriales, cisternas, poros y centriolos.
- La estructura activa tiene una etiqueta con línea indicadora. Puedes aislarla, girarla y ampliarla.
- **Ver libro** muestra una página del material aportado para contrastar la explicación; en el atlas cambia según la estructura.
- La línea temporal recorre **todas las etapas del proceso**, no solamente un movimiento local. El porcentaje cambia de etapa y de modelo.
- Reproducir avanza automáticamente; Pausar detiene; ↶ reinicia el proceso; Anterior y Siguiente permiten controlar la exposición.
- Al completar el proceso, la reproducción se detiene e indica «Proceso completo». Reproducir desde el final comienza otra vez. Para cambiar de tema utiliza Siguiente tema o el menú.

## Abrir

1. Descomprime el ZIP completo.
2. Abre `index.html` en Chrome, Edge, Firefox o Safari con WebGL habilitado.
3. Conserva las carpetas y los archivos junto al HTML. No abras el HTML dentro del visor del ZIP.

No necesita servidor, compilación, cuenta, claves ni conexión para las funciones incluidas. El visor de archivos de ChatGPT puede no ejecutar WebGL; descarga el ZIP y abre la carpeta en un navegador.

## Subir a GitHub Pages

1. En tu repositorio de esta exposición, abre `Add file → Upload files`.
2. Sube **el contenido de esta carpeta**, no solo el HTML. `index.html` debe quedar en la raíz, junto a los JS y CSS. Mantén las carpetas `vendor`, `documentos` y `fuentes`.
3. Escribe como mensaje del commit: `Actualizar atlas celular y corregir reproducción`. Pulsa `Commit changes`.
4. En `Settings → Pages`, selecciona la rama `main` y la carpeta `/(root)` si utilizas publicación desde una rama.
5. Espera a que GitHub termine la publicación y abre su dirección de Pages. Recarga con Ctrl+F5 o Cmd+Shift+R para evitar la versión antigua.

Las rutas son relativas; funcionan bajo el nombre de un repositorio. El paquete contiene menos de 100 archivos. Si sustituyes la versión anterior, reemplaza los archivos con el mismo nombre y sube también los nuevos. Los PDF antiguos no son utilizados por esta revisión.

## Exposición y laboratorio

- **Exponer:** amplía el modelo y oculta el temario. Solicita pantalla completa al navegador.
- **Para estudiar:** muestra fundamentos y las explicaciones acumuladas. «Leer todas» despliega el tema completo.
- **Ver mis notas:** abre el guion para hablar; se oculta al activar exposición.
- **Reproducir / Pausar:** controla el proceso del tema. El selector permite 4, 8 o 15 segundos por etapa.
- **Línea temporal:** desplázala para ir a otra etapa. En el atlas se observa cómo se añaden o retiran estructuras.
- **↶:** vuelve al comienzo del proceso. **Anterior / Siguiente:** cambia un paso.
- Arrastra con ratón o un dedo para girar. Usa + / − o la rueda para zoom. ↺ restablece la vista.
- Selecciona una estructura en el modelo o en la lista. **Aislar** permite explorarla por separado; **Ver conjunto** restaura el contexto.
- El texto largo tiene su propio desplazamiento: los controles del laboratorio permanecen visibles.
- El menú hamburguesa permite acceder al temario y a cuatro temas de color en pantallas pequeñas.

## PDF y fuentes

- **Guion PDF:** contenido completo, fundamentos, pasos, notas, tablas, preguntas, respuestas y referencias.
- **PDF del tema:** descarga individual del tema activo.
- `documentos` contiene las copias físicas; `recursos.js` incorpora los mismos PDF para descargas fiables en local y GitHub Pages.
- `fuentes` contiene páginas de referencia de los libros aportados. Se identifican por libro y número de hoja del PDF; el número impreso puede ser diferente.

Las explicaciones se basan en el Word y los dos libros facilitados: Thompson & Thompson, *Genética en medicina*, 7.ª edición, y Evans, *Lo esencial en Célula y genética*, 3.ª edición. Cuando las fuentes difieren, se indica la precisión aplicada. Las cuatro denominaciones de fases de fecundación proceden de la consigna; se distingue lo que desarrollan los libros de los detalles que no documentan en esos apartados.

Los modelos son **reconstrucciones didácticas sin escala**, no micrografías, modelos atómicos ni herramientas diagnósticas. Se utilizan colores convencionales. La forma general y las relaciones se contrastan con las figuras; no debe interpretarse cada detalle gráfico como una estructura resuelta experimentalmente. Para reparto cromosómico se usa el modelo reducido 2n = 4; las cifras humanas correspondientes se explican en texto.

## Código

- `index.html`: estructura y controles.
- `estilos.css`: diseño y adaptación de pantallas.
- `contenido.js`: explicación, fundamentos, preguntas, fuentes y correspondencia con el Word.
- `laboratorio.js`: motor base de geometrías e interacción.
- `atlas.js`: reconstrucciones, corte, incorporación de estructuras y aislamiento.
- `app.js`: navegación, reproducción, línea temporal, modo exposición, preguntas y descargas.
- `recursos.js`: PDF incorporados.
- `vendor/three.min.js`: Three.js r160, licencia MIT incluida.

Editar un texto en `contenido.js` no regenera automáticamente los PDF: si modificas contenido, actualiza también sus documentos y las copias incorporadas.
