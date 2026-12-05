[English](Archives) · **Español**

# Archivos comprimidos

## Recorrer un archivo comprimido

Pulsa **Enter** (o haz doble clic) sobre un archivo comprimido para abrirlo en el panel como si fuera una carpeta.
Dentro, todo funciona como en una carpeta: moverse, ordenar, filtrar, buscar al teclear, ver archivos con F3 y
copiarlos afuera con F5. Retroceso en la raíz del archivo (o `..`) te devuelve a la carpeta que lo contiene, con el
cursor sobre él.

Estos formatos se pueden abrir:

| Formato | Nombres de archivo |
|---|---|
| ZIP | `.zip` |
| 7-Zip | `.7z` |
| RAR | `.rar` |
| TAR | `.tar` |
| TAR + gzip | `.tar.gz`, `.tgz` |
| TAR + bzip2 | `.tar.bz2`, `.tbz2`, `.tbz` |
| TAR + xz | `.tar.xz`, `.txz` |

El archivo comprimido se reconoce por su nombre. Uno dentro de otro se abre igual, y también uno que está en un
servidor SFTP.

En el panel, los archivos comprimidos son **de solo lectura**: puedes copiar desde ellos, pero no borrar ni crear nada
dentro, copiar hacia ellos ni mover lo que tienen.

Lo que no se puede abrir:

- archivos comprimidos cifrados (con contraseña): el panel dice "Este archivo comprimido está cifrado.";
- archivos RAR divididos en varios volúmenes;
- entradas de un ZIP comprimidas con un método distinto de los habituales (sin compresión o Deflate): "Este archivo
  comprimido usa un formato que no se puede leer.";
- archivos dañados: el panel dice "Este archivo comprimido está dañado y no se puede leer." Los archivos que se leen de
  un ZIP, 7z o RAR se comprueban contra sus sumas de verificación guardadas, así que uno dañado se informa en lugar de
  entregarse como si estuviera bien.

## Empaquetar (Alt+F5)

Selecciona lo que quieres empaquetar y pulsa **Alt+F5** (⌥F5 en macOS), o usa el botón **Empaquetar** de la barra de
herramientas.

El diálogo **Empaquetar** sugiere un archivo comprimido en la carpeta del otro panel, con el nombre de lo que
empaquetas (o el de la carpeta actual si son varias cosas). Elige el **Formato:**

| Formato | Crea |
|---|---|
| ZIP | `.zip` |
| TAR | `.tar` |
| TAR.GZ | `.tar.gz` |
| TAR.BZ2 | `.tar.bz2` |

Elegir un formato cambia el sufijo del nombre; escribir un nombre con uno de esos sufijos elige su formato. 7z, RAR y
tar.xz se pueden abrir, pero no crear.

Antes de hacer nada, el diálogo avisa si el nombre no termina en un sufijo que se pueda empaquetar, si su carpeta no
existe o si el lugar es de solo lectura. También se puede empaquetar en una carpeta de un servidor.

Conviene saber:

- Las carpetas se empaquetan con todo lo que tienen, también las vacías. Se conservan las fechas y, en macOS y Linux,
  los permisos de Unix como el de ejecución.
- Los enlaces simbólicos todavía no se empaquetan; aparecen como omitidos.
- El archivo comprimido se escribe con un nombre temporal y solo toma su nombre real al terminar.
- Si un archivo cambia de tamaño mientras se empaqueta, el archivo comprimido se abandona en lugar de guardarse con
  una entrada rota.
- Si ya existe un archivo comprimido con ese nombre, aparece la pregunta de siempre, **Ya existe**. Reemplazarlo no
  se puede deshacer; deshacer la creación de uno nuevo lo borra.

### macOS: omitir .DS_Store, __MACOSX y los archivos ._

En macOS, el sistema deja archivos propios junto a los tuyos: `.DS_Store` (cómo muestra el Finder una carpeta),
archivos `._nombre` (atributos extendidos en unidades que no pueden guardarlos) y carpetas `__MACOSX` (que dejan los
archivos comprimidos hechos con el Finder). Dentro de un archivo comprimido no sirven, y en Windows o Linux parecen
basura.

En [Configuración](Configuracion) › **Empaquetar**, dos casillas, marcadas por defecto, los dejan fuera de los
archivos comprimidos nuevos:

- **Omitir los archivos .DS_Store**
- **Omitir las carpetas __MACOSX y los archivos ._**

Lo que se omite no se informa como omitido. Esta sección solo existe en macOS; en Windows y Linux se empaqueta todo.
Desempaquetar, copiar y probar no cambian.

## Desempaquetar (Alt+F9)

Selecciona uno o más archivos comprimidos y pulsa **Alt+F9** (⌥F9), o usa el botón **Desempaquetar** de la barra de
herramientas.

El diálogo **Desempaquetar** sugiere la carpeta del otro panel, con la casilla **En una carpeta con el nombre de cada
archivo comprimido**:

- **Marcada** (por defecto): cada archivo comprimido va a su propia carpeta, con su nombre sin el sufijo:
  `respaldo.tar.gz` → `respaldo`. Así no se mezclan los archivos de distintos comprimidos.
- **Sin marcar**: el contenido va directo a la carpeta de destino.

Tu elección se recuerda hasta que cierras la aplicación.

Desempaquetar es una copia: tiene el mismo progreso, las mismas preguntas de conflicto y el mismo deshacer que F5.
Ninguna entrada puede terminar fuera de la carpeta de destino, sean cuales sean los nombres que traiga el archivo.

Para sacar solo algunos archivos, abre el comprimido con Enter, selecciónalos y cópialos con F5.

## Probar (Alt+Mayús+F9)

Selecciona uno o más archivos comprimidos y pulsa **Alt+Mayús+F9** (⌥⇧F9), o usa el botón **Probar** de la barra de
herramientas. Cada archivo que contienen se lee hasta el final y se comprueba. La ventana **Prueba de archivos
comprimidos** muestra el resultado, también cuando no hay ningún problema: "12 archivos probados: no se encontraron
errores.", o cada entrada dañada.

Un `.tar` sin comprimir no guarda sumas de verificación, así que solo se puede comprobar su estructura; el resultado lo
dice.

Si ninguno de los elementos seleccionados es un archivo comprimido, la aplicación lo dice sin preguntar nada.
