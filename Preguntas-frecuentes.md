[English](FAQ) · **Español**

# Preguntas frecuentes

## Instalar y abrir

**macOS dice que la aplicación no se puede abrir o que no se puede verificar.**
La aplicación todavía no está notarizada por Apple. Permítela una vez desde **Ajustes del Sistema › Privacidad y
seguridad › Abrir igualmente**, como se explica en [Instalación](Instalacion#la-primera-vez-que-la-abres). Si macOS dice
que la aplicación "está dañada", el comando `xattr -dr com.apple.quarantine` que aparece ahí lo resuelve.

**Windows dice "Windows protegió su PC".**
El instalador todavía no tiene firma de código. Pulsa **Más información** y después **Ejecutar de todas formas**.

**El AppImage no se abre con doble clic.**
Primero dale permiso de ejecución: `chmod +x TekiumCommander-*.AppImage`, o marca "Permitir ejecutar el archivo como
programa" en las propiedades de tu gestor de archivos.

## Teclado

**Las teclas de función cambian el volumen o el brillo (Mac y algunos portátiles).**
Mantén **Fn** al pulsarlas, o conviértelas en teclas de función estándar: en macOS, en **Ajustes del Sistema ›
Teclado** ("Usar las teclas F1, F2, etc. como teclas de función estándar"); en portátiles, normalmente con Fn+Esc o un
ajuste del firmware.

**Alt+F5, Alt+F9 o Alt+Mayús+F9 no hacen nada en Linux.**
Algunos escritorios se quedan con Alt+teclas de función. Activa la barra de herramientas (clic derecho en la franja
superior › **Mostrar la barra de herramientas**) y usa **Empaquetar**, **Desempaquetar** y **Probar**, o cambia el
atajo del escritorio.

**Mi teclado de Mac no tiene tecla Insert.**
Usa Mayús+↓/Mayús+↑ o Espacio para seleccionar entradas.

**¿Dónde está Alt en un Mac?**
Es la tecla ⌥ Opción. Los atajos con Ctrl usan ⌘ en macOS, salvo Ctrl+Tab para las pestañas.

**Al escribir una letra el cursor salta en vez de ejecutar un atajo.**
Es la búsqueda al teclear: las letras escritas sobre la lista saltan a un nombre que coincide. Los atajos con Ctrl, ⌘,
Alt o teclas de función no se ven afectados. Pulsa Esc para terminar una búsqueda.

## Archivos y carpetas

**No aparece un archivo que creé en otro programa.**
En tu disco aparece solo en una fracción de segundo; mientras corre una operación o hay una pregunta abierta, aparece
cuando terminan. Dentro de un archivo comprimido, en un servidor SFTP o en una unidad de red nada le avisa al panel:
pulsa Ctrl+R (⌘R) para volver a leer la carpeta.

**En Windows, F8 pregunta si borrar definitivamente.**
La Papelera de reciclaje de Windows todavía no se usa, así que la aplicación ofrece el borrado definitivo y pide
confirmación. El borrado definitivo no se puede deshacer.

**Enter sobre un archivo no hace nada o muestra un error.**
Enter abre un archivo de tu disco con la aplicación que tu sistema usa para él. Si no hay ninguna, un aviso lo dice.
Los archivos dentro de comprimidos o en servidores todavía no se pueden abrir con otra aplicación: míralos con F3 o
cópialos a tu disco.

**¿Cómo cambio el nombre de un archivo?**
Todavía no hay un comando para renombrar.

**¿Cómo busco archivos en subcarpetas?**
Todavía no hay búsqueda entre carpetas. En la carpeta actual, escribe el principio de un nombre para saltar a él, o usa
la caja **Filtrar**.

**F4 Editar aparece en gris.**
No hay un editor incluido. Pulsa Enter para abrir un archivo con su aplicación de siempre, o F3 para verlo.

**Deshacer dice que algo no se pudo deshacer.**
Los archivos sobrescritos y los borrados definitivamente no se pueden recuperar, y las entradas que cambiaron después
de la operación quedan como están. Ver [Operaciones con archivos](Operaciones-con-archivos#deshacer).

## Archivos comprimidos y visores

**Un archivo comprimido no se abre.**
Los comprimidos cifrados y los RAR en varios volúmenes no se pueden abrir. Uno dañado lo dice. El soporte de archivos
comprimidos se carga apenas aparece la ventana, así que en el primer instante tras abrir la aplicación todavía no se
reconoce un archivo comprimido.

**F3 dice que ningún visor puede mostrar el archivo.**
El formato no es uno de los que aparecen en [Visores](Visores). Tampoco se pueden abrir los PDF, Word, Excel y
PowerPoint con contraseña, ni los formatos antiguos `.doc`, `.xls` y `.ppt`.

## Servidores

**"La clave del servidor cambió desde que se confió en ella."**
El servidor presentó una clave distinta de la que aceptaste. Puede significar que alguien está interceptando la
conexión. Si sabes que el servidor se reinstaló o cambió su clave, borra su entrada vieja de `~/.ssh/known_hosts` (o de
la lista propia de la aplicación, en la carpeta de datos) y vuelve a conectarte.

**No funciona el alias de mi `~/.ssh/config`.**
`~/.ssh/config` todavía no se lee. Escribe la dirección completa: `sftp://usuario@servidor:puerto/ruta`.

**El servidor pide un código de un solo uso.**
El inicio de sesión en dos pasos todavía no está disponible; solo claves y contraseñas.

## Actualizaciones

**La Configuración dice "Esta copia no se instaló con el paquete, así que no puede actualizarse sola."**
Estás usando una copia que no se instaló desde un paquete publicado, por ejemplo una compilada desde el código.
Descarga una versión publicada para tener actualizaciones automáticas.

**La Configuración dice "No se ha definido una dirección donde buscar actualizaciones."**
Esta copia se compiló sin dirección de actualizaciones, lo que pasa con las copias armadas a mano. Las descargas
publicadas la tienen.

**No se pudieron buscar actualizaciones.**
El motivo aparece después del mensaje (sin red, por ejemplo). La aplicación vuelve a intentarlo la próxima vez que
arranca, o cuando pulsas **Buscar ahora**.

## Configuración e idioma

**¿Cómo vuelvo a la configuración por defecto?**
Cierra la aplicación y borra `settings.json` de tu [carpeta de datos](Instalacion#carpeta-de-datos). Esto también
olvida las pestañas y la posición de la ventana.

**La ventana no se vuelve translúcida.**
Tu sistema no lo permitió (en Linux hace falta un compositor); la Configuración lo dice en **Ventana**.

**Agregué un archivo `.po` pero el idioma no aparece en la lista.**
Vuelve a abrir la aplicación: la lista se lee al arrancar. Comprueba que el archivo esté en la carpeta `lang` de tu
carpeta de datos, que su nombre sea un código de idioma (`fr.po`, `pt-BR.po`) y que termine en `.po`.

## Cerrar

**Al cerrar, la aplicación pregunta por una operación en curso.**
Todavía corre una copia, un movimiento o un borrado. **Cancelar y salir** la detiene sin dejar nada a medias y cierra.
Si no, la operación sigue.
