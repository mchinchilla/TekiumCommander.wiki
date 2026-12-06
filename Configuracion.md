[English](Settings) · **Español**

# Configuración

Abre la Configuración con el botón del engranaje, arriba a la derecha de la ventana, o con **Ctrl+,** (**⌘,** en
macOS). Los cambios se aplican al instante y se guardan solos; **Cerrar** (o Enter, o Esc) cierra la ventana.

## Ventana

Cómo se dibuja el fondo de la ventana:

- **Sólida** (por defecto);
- **Translúcida**: se ve lo que hay detrás de la ventana;
- **Desenfocada**: lo que hay detrás, desenfocado.

Una ventana transparente obliga al sistema a redibujar lo que hay detrás, y con gráficos modestos se puede notar. Si el
sistema no lo permite (por ejemplo, un escritorio Linux sin compositor), la ventana sigue sólida y la Configuración lo
dice.

## Esquinas

Esquinas **Redondeadas** (por defecto) o **Rectas** en paneles, cajas, botones y diálogos.

## Filas

La altura de las filas de los paneles: **Compactas**, **Normales** (por defecto) u **Holgadas**.

## Barra de herramientas

La barra de herramientas está **oculta por defecto**. Actívala aquí, o haz clic derecho en la franja superior de la
ventana y elige **Mostrar la barra de herramientas** (el mismo menú tiene **Ocultar la barra de herramientas** y
**Personalizar la barra…**, que abre la Configuración).

- **Mostrar la barra de herramientas**
- **Mostrar etiquetas**: íconos con su nombre, o solo íconos. Si la ventana es muy angosta, las etiquetas se quitan
  desde el final para que los botones sigan cabiendo. Al pasar el ratón por un botón se ve su nombre y su atajo.
- **Botones:** elige qué botones mostrar. Siempre aparecen en este orden, en cuatro grupos:

| Grupo | Botones |
|---|---|
| Navegación | **Atrás**, **Adelante**, **Subir**, **Recargar**, **Conexiones** |
| Operaciones | **Copiar**, **Mover**, **Renombrar**, **Nueva carpeta**, **Eliminar** |
| Archivos comprimidos | **Empaquetar**, **Desempaquetar**, **Probar** |
| Deshacer | **Deshacer** (gris cuando no hay nada que deshacer) |

Los botones hacen exactamente lo mismo que sus teclas (ver [Atajos de teclado](Atajos-de-teclado)), y después de un
clic el teclado sigue en la lista de archivos.

## Empaquetar (solo macOS)

Dos casillas, marcadas por defecto, que dejan fuera de los archivos comprimidos que crees los archivos propios de
macOS:

- **Omitir los archivos .DS_Store**
- **Omitir las carpetas __MACOSX y los archivos ._**

Ver [Archivos comprimidos](Archivos-comprimidos#macos-omitir-ds_store-__macosx-y-los-archivos-_). Esta sección no
aparece en Windows ni en Linux.

## Actualizaciones

- **Buscar actualizaciones una vez al día** (marcada por defecto): la aplicación busca una versión nueva como mucho una
  vez al día, después de arrancar, y la descarga en segundo plano.
- **Buscar ahora**: busca en el momento, aunque la búsqueda diaria esté apagada.
- Debajo, el estado actual: "Buscando actualizaciones…", "La versión X es la más reciente.", el avance de la descarga,
  o por qué falló una búsqueda.

En [Instalación › Actualizaciones](Instalacion#actualizaciones) se explica cómo se instala una actualización.

Abajo de la ventana se ve qué versión estás usando.

## Fuera de la ventana de Configuración

Dos opciones viven en la franja superior de la ventana principal, siempre a mano:

- **Archivos ocultos**: muestra u oculta las entradas ocultas en los paneles.
- **La lista de idiomas**: el idioma de la interfaz. **Como el sistema** sigue el idioma de tu sistema. Ver
  [Idiomas](Idiomas).

Las dos se recuerdan entre sesiones.

## Qué más se recuerda

Sin necesidad de configurar nada, la aplicación también recuerda las pestañas de los dos paneles y la posición y el
tamaño de la ventana, y los restaura la próxima vez que se abre.

## El archivo de configuración

Todo se guarda en `settings.json`, en tu [carpeta de datos](Instalacion#carpeta-de-datos). Es JSON plano. Un valor que
la aplicación no puede leer se reemplaza por el de por defecto y el resto del archivo se respeta. Si el archivo no se
puede escribir, la Configuración avisa que los cambios durarán solo hasta cerrar la aplicación.
