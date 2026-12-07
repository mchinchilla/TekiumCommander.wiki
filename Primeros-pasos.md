[English](Getting-Started) · **Español**

# Primeros pasos

## La ventana

De arriba hacia abajo:

- **La franja superior.** A la izquierda, la barra de herramientas si la activaste (al principio está oculta, ver
  [Configuración](Configuracion)). A la derecha, la casilla **Archivos ocultos**, la lista de idiomas y el botón de
  Configuración (el engranaje).
- **Dos paneles**, uno junto al otro. Cada uno tiene:
  - la **barra de ruta** con la ruta completa de la carpeta, y al lado la caja **Filtrar**;
  - los encabezados de columna **Nombre**, **Ext**, **Tamaño** y **Modificado**;
  - la lista de entradas, con una fila `..` arriba para subir;
  - una línea de estado abajo: cuántas carpetas y archivos hay, cuántos están seleccionados, el texto que estás
    escribiendo para buscar un nombre, o un problema con la carpeta.
- **Una franja de progreso**, solo mientras corre una operación, con su botón **Cancelar**.
- **Una franja de actualización**, solo cuando se descargó una versión nueva (ver [Instalación](Instalacion#actualizaciones)).
- **La barra de teclas de función**: **F3 Ver**, **F5 Copiar**, **F6 Mover**, **F7 Nueva carpeta**, **F8 Eliminar** y
  **F10 Salir**. También se pueden pulsar con el ratón. **F4 Editar** aparece, pero todavía no está disponible.

Un panel está **activo**: se ve resaltado y el teclado actúa sobre él. El otro es el **destino**: copiar y mover envían
ahí.

## Moverse

| Tecla | Qué hace |
|---|---|
| ↑ ↓ | Mover el cursor |
| RePág / AvPág | Mover el cursor una pantalla |
| Inicio / Fin | Primera / última entrada |
| Enter | Abrir la carpeta o el archivo comprimido del cursor; cualquier otro archivo se abre con su aplicación |
| Retroceso | Subir una carpeta (lo mismo que Enter sobre `..`) |
| Alt+← / Alt+→ (⌥← / ⌥→ en macOS) | Atrás / adelante en el historial del panel |
| Tab o Mayús+Tab | Activar el otro panel |
| Ctrl+R (⌘R en macOS) | Volver a leer la carpeta |

El doble clic hace lo mismo que Enter. Un clic en cualquier parte de un panel lo vuelve activo.

**Abrir un archivo con su aplicación:** Enter o doble clic sobre un archivo de tu disco lo entrega a la aplicación que
tu sistema usa para él, igual que en el Finder o el Explorador. La excepción son los archivos comprimidos: se abren
dentro del panel (ver [Archivos comprimidos](Archivos-comprimidos)). Los archivos que están dentro de un comprimido o en
un servidor SFTP todavía no se pueden abrir así: míralos con F3 o cópialos antes a tu disco. Si el sistema no tiene una
aplicación para un archivo, un aviso lo dice.

**Los paneles siguen los cambios solos.** Cuando otro programa (una terminal, el Finder, una descarga) agrega, borra o
cambia archivos en una carpeta de tu disco, el panel que la muestra se actualiza en una fracción de segundo. El cursor,
las marcas y el lugar donde desplazaste la lista no se mueven. Si se borra la carpeta misma, el panel sube a la más
cercana que siga existiendo. Mientras TekiumCommander hace una operación o te pregunta algo, los paneles esperan y se
ponen al día al terminar.

Dentro de archivos comprimidos, en servidores SFTP y en algunas unidades de red nada le avisa al panel: pulsa Ctrl+R
(⌘R) para volver a leer la carpeta.

## Ordenar

Haz clic en un encabezado de columna para ordenar por ella; otro clic invierte el orden. Una flecha muestra la columna y
la dirección actuales. Las carpetas siempre quedan arriba de los archivos.

Los nombres se ordenan como se leen: `archivo2` va antes que `archivo10`, mayúsculas y minúsculas no se separan, y el
orden sigue el formato regional de tu sistema (en español, la `ñ` va después de la `n`). Las extensiones compuestas,
como `.tar.gz`, se muestran y se ordenan como una sola.

## Seleccionar varias entradas

| Tecla | Qué hace |
|---|---|
| Insert | Seleccionar o quitar la selección y bajar |
| Mayús+↓ / Mayús+↑ | Seleccionar o quitar la selección y moverse (útil en teclados de Mac, que no tienen Insert) |
| Espacio | Seleccionar o quitar la selección sin moverse |

Las entradas seleccionadas se ven resaltadas, y la línea de estado dice cuántas hay. Las operaciones (copiar, mover,
borrar, empaquetar…) actúan sobre lo seleccionado o, si no hay nada seleccionado, sobre la entrada del cursor.

Ir a otra carpeta borra la selección. Una entrada que deja de verse (borrada, oculta por el filtro o por la casilla de
archivos ocultos) pierde su selección, así que una operación nunca actúa sobre algo que no ves.

## Buscar un nombre al teclear

Empieza a escribir mientras la lista tiene el teclado. El cursor salta al primer nombre que **empieza** por lo que
escribiste. El texto aparece abajo en el panel, junto a una lupa, y se resalta cuando nada coincide.

- Las teclas que llegan seguidas se suman; después de una pausa de un segundo, la siguiente empieza una búsqueda nueva.
- Repetir la misma letra (`b`, `b`, `b`) pasa al siguiente nombre que empieza por ella, dando la vuelta.
- No se distinguen mayúsculas ni acentos, según las reglas de tu región.
- Mientras escribes un nombre, Espacio agrega un espacio y Retroceso borra el último carácter. Esc termina la búsqueda.

## Filtrar la lista

Escribe en la caja **Filtrar** para ver solo algunos archivos:

- Con `*` o `?` es un patrón: `*.pdf`, `informe-??.xlsx`.
- Sin ellos, muestra los archivos cuyo nombre contiene el texto: `factura`.

No distingue mayúsculas. Las carpetas siempre se muestran, para que puedas seguir moviéndote con un filtro puesto.
Vacía la caja para volver a ver todo.

## La barra de ruta

Haz clic en la barra de ruta, escribe o pega una ruta y pulsa Enter para ir ahí. También acepta direcciones de
servidor como `sftp://ana@example.org/srv` (ver [Servidores remotos](Servidores-remotos)). Una ruta se interpreta
según dónde está el panel: en un servidor, `/srv` es la `/srv` del servidor; para volver a tu disco desde ahí, escribe
`file://` antes de la ruta. Si la dirección no sirve, el panel dice por qué y se queda donde estaba.

## Pestañas

Cada panel puede tener varias pestañas, cada una con su carpeta, su historial, su selección, su orden y su filtro.

| Tecla | Qué hace |
|---|---|
| Ctrl+T (⌘T en macOS) | Pestaña nueva en el panel activo, en la misma carpeta |
| Ctrl+W (⌘W en macOS) | Cerrar la pestaña actual (la última pestaña de un panel no se cierra) |
| Ctrl+Tab / Ctrl+Mayús+Tab | Pestaña siguiente / anterior del panel activo (Ctrl también en macOS, porque ⌘Tab es del sistema) |

La tira de pestañas aparece sobre un panel solo cuando tiene más de una. Un clic en una pestaña la muestra; un clic con
el botón del medio la cierra. Al pasar el ratón por encima se ve su ruta completa. Una pestaña a la que vuelves lee su
carpeta otra vez.

Al cerrar la aplicación se recuerdan las pestañas de los dos paneles, también las que están dentro de archivos
comprimidos o en servidores, y se vuelven a abrir la próxima vez. Al arrancar solo se lee la pestaña visible de cada
lado; las demás esperan a que las muestres.

## Archivos ocultos

La casilla **Archivos ocultos** de la franja superior muestra u oculta las entradas ocultas: los nombres que empiezan
con punto en macOS y Linux, y las entradas que el sistema marca como ocultas. La elección se recuerda.

## La ventana

La ventana vuelve a abrirse donde la dejaste, con el mismo tamaño, y maximizada si lo estaba. Si ese lugar ya no está
en ninguna pantalla (por ejemplo, se desconectó un monitor), se abre en la posición por defecto.
