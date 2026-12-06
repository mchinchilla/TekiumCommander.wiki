[English](Viewers) · **Español**

# Visores

Pulsa **F3** (o haz clic en **F3 Ver**) sobre un archivo para mirarlo sin salir de TekiumCommander. El archivo se abre
en una ventana propia; la ventana principal sigue disponible y puedes tener varios visores abiertos. **Esc**, **F3** o
**F10** cierran un visor.

Los visores funcionan igual en tu disco, dentro de un archivo comprimido y en un servidor SFTP. Leen solo lo que
necesitan, así que un archivo grande aparece rápido incluso con una conexión lenta.

El visor se elige mirando el contenido del archivo, no solo su nombre: un archivo de texto se abre como texto se llame
como se llame, y un archivo binario nunca se muestra como basura porque su nombre termine en `.txt`. Si ningún visor
reconoce un archivo, la aplicación dice "Ningún visor instalado puede mostrar este archivo."

Las teclas de todos los visores están en [Atajos de teclado](Atajos-de-teclado#visores).

## Texto

Cualquier archivo de texto: código fuente, configuración, registros, `Makefile`, `.env`, archivos sin extensión…

- Codificaciones: UTF-8, UTF-16 y UTF-32 (UTF-16 con o sin marca de orden de bytes), y archivos antiguos en
  Windows-1252.
- Un archivo grande muestra su primera pantalla enseguida, sin leerse entero. El pie muestra la codificación, el tamaño
  y la cantidad de líneas ("12 000 líneas por ahora" mientras todavía cuenta).
- Desplázate con las flechas, RePág/AvPág o Espacio, Inicio/Fin. Ctrl+←/→ se desplaza a los lados más rápido.

Un archivo `.svg` se abre como texto.

## Imágenes

PNG, JPEG, GIF, BMP, WebP e ICO.

- La imagen se abre ajustada a la ventana, derecha (se aplica la rotación de la foto) y nunca más grande que su tamaño
  propio.
- **+** y **−**, o Ctrl+rueda del ratón (⌘ en macOS): zoom de 5 % a 1600 %. **0**: ajustar a la ventana. **1**: tamaño
  real. Las flechas y la rueda la desplazan.
- El pie muestra el formato, el tamaño original en píxeles, el tamaño del archivo y el zoom.
- Un GIF animado muestra su primer cuadro. Una imagen demasiado grande para mostrarla sin riesgo lo dice, con su tamaño.

TIFF, HEIC, AVIF y PSD no se pueden ver.

## PDF

Documentos PDF, dibujados con PDFium, el motor que usa Chrome.

- Las páginas se muestran una debajo de otra, ajustadas al ancho de la ventana. "Página 3 de 12" indica dónde estás.
- AvPág o Espacio: página siguiente. RePág: página anterior. **0**: ajustar al ancho. **1**: tamaño real. **+**/**−** o
  Ctrl+rueda: zoom.
- Los PDF con contraseña y los de más de 512 MB todavía no se pueden abrir. Buscar y seleccionar texto todavía no está
  disponible.

## Documentos de Word (.docx)

Texto con formato que se ajusta al ancho de la ventana: títulos, párrafos, listas, tablas, imágenes, negrita, cursiva y
colores.

- **+**/**−**: zoom de 50 % a 300 %. **0** o **1**: 100 %.
- Se puede seleccionar y copiar texto dentro de un párrafo.
- Una imagen que no se puede mostrar aparece como un recuadro con el texto "Imagen que no se puede mostrar".
- No se ve: la paginación, los encabezados y pies de página, las notas al pie y al final, los comentarios. El texto usa
  la fuente de la aplicación, no la del documento.
- Los `.doc` antiguos y los documentos con contraseña no se pueden abrir.

## Markdown (.md)

Los archivos Markdown se ven con formato, en la misma ventana que los documentos de Word: títulos, negrita, cursiva,
tachado, código, vínculos, listas y listas de tareas, citas, alertas de GitHub (`> [!NOTE]`), tablas con su
alineación, bloques de código y líneas horizontales.

- Nombres que se reconocen: `.md`, `.markdown`, `.mdown`, `.mkd`, `.mkdn`, `.mdwn`, `.mdtxt` y `.mdtext`, hasta 4 MB.
  Un archivo más grande, o un `.mdx`, se abre en el visor de texto.
- Teclas y zoom como en los documentos de Word: **+**/**−** de 50 % a 300 %, **0** o **1** para 100 %.
- **Las imágenes** se muestran si están junto al documento (`img/logo.png`, `../a.png`): en tu disco, dentro de un
  archivo comprimido o en el servidor. Nunca se descargan imágenes de la web, y las SVG no se muestran; en su lugar
  aparece su descripción.
- **Los vínculos** se ven en azul, pero no se abren.
- El HTML del documento muestra su texto, sin etiquetas.
- No se ve: el resaltado de sintaxis, las notas al pie, las fórmulas ni los diagramas (Mermaid).
- Para ver el Markdown fuente, abre el archivo con su aplicación con Enter.

## Libros de cálculo (.xlsx)

Libros de Excel como hojas, con una pestaña por cada hoja visible en la parte de abajo de la ventana.

- Cada valor se muestra con el formato que dice el libro (fechas, monedas, porcentajes, decimales) y con el formato de
  tu región. `VERDADERO` y `FALSO` aparecen en tu idioma.
- Las fórmulas muestran su último resultado guardado.
- Las flechas, Tab y Mayús+Tab mueven la celda seleccionada; RePág/AvPág, una pantalla; Ctrl+RePág/AvPág cambian de
  hoja; Ctrl+Inicio y Ctrl+Fin van a la primera celda y a la última con contenido. Ctrl+C (⌘C) copia el valor de la
  celda seleccionada tal como se ve.
- El pie muestra la dirección de la celda y su valor completo, el formato, el tamaño del archivo y el zoom.
- Los libros muy grandes se cortan a los 4 millones de celdas; el visor lo avisa ("Solo se muestran las primeras …
  filas").
- No se ven: gráficos, imágenes y formas, formato condicional, comentarios.
- Los `.xls` antiguos, los `.xlsb` y los libros con contraseña no se pueden abrir.

## Presentaciones (.pptx)

Presentaciones de PowerPoint diapositiva por diapositiva, con su tema, fondos, formas, texto, tablas e imágenes.

- AvPág o Espacio: diapositiva siguiente. RePág: diapositiva anterior. **0**: ajustar a la ventana. **1**: tamaño real.
  **+**/**−** o Ctrl+rueda: zoom.
- "Diapositiva 2 de 10" indica dónde estás; las diapositivas ocultas se marcan como **Oculta**.
- Las notas del orador, si hay, aparecen en un panel **Notas** debajo de la diapositiva.
- Los gráficos, diagramas, vídeo o audio y objetos incrustados aparecen como un recuadro con su nombre. Las animaciones
  y transiciones no se reproducen.
- Los `.ppt` antiguos y las presentaciones con contraseña no se pueden abrir.
