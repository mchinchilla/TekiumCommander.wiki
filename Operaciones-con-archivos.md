[English](File-Operations) · **Español**

# Operaciones con archivos

Las operaciones siempre van **del panel activo hacia el otro**, y actúan sobre las entradas seleccionadas o, si no hay
nada seleccionado, sobre la entrada del cursor. La fila `..` nunca se incluye. Cada operación pregunta antes, así que
una tecla pulsada por error no hace nada por sí sola.

| Tecla | Operación |
|---|---|
| F5 | Copiar |
| F6 | Mover |
| Mayús+F6 o F2 | Renombrar la entrada del cursor |
| F7 | Carpeta nueva |
| F8 | Enviar a la papelera |
| Mayús+F8 | Borrar definitivamente |
| Ctrl+Z (⌘Z en macOS) | Deshacer |

Los mismos comandos están en la barra de teclas de función y, si la activas, en la barra de herramientas.

## Copiar y mover

F5 abre **Copiar** y F6 abre **Mover**: "Copiar 3 elementos a:" con la carpeta del otro panel ya escrita y
seleccionada. Pulsa Enter para aceptarla o escribe otra carpeta. El destino debe ser la ruta completa de una carpeta que
exista, en tu disco o en un servidor (`sftp://…`). Si el destino no sirve (no existe o es de solo lectura), el diálogo
dice por qué y te deja corregirlo.

Copiar una carpeta copia todo lo que tiene dentro. Copiar una carpeta dentro de sí misma se rechaza.

Puedes copiar **desde** un archivo comprimido o un servidor y **hacia** un servidor. Los archivos comprimidos son de
solo lectura: se puede copiar desde ellos, pero no mover lo que tienen, borrar dentro de ellos ni copiar hacia ellos.
Para crear un archivo comprimido usa [Empaquetar](Archivos-comprimidos#empaquetar-altf5).

Los enlaces simbólicos dentro de una carpeta copiada se omiten por ahora y aparecen en el informe del final.

## Carpeta nueva

F7 pide el **Nombre de la carpeta nueva:** y la crea en el panel activo. El cursor queda sobre ella.

## Renombrar

Mayús+F6, como en Total Commander, o F2, como en el Explorador de Windows y los gestores de archivos de Linux, renombra la entrada del cursor, archivo o carpeta, en su misma carpeta. También lo hace el botón **Renombrar** de la barra de herramientas. Las marcas
no cuentan y se conservan; sobre `..` no pasa nada.

- El diálogo muestra el nombre actual con solo la parte antes de la extensión seleccionada: en `notas.txt`, `notas`.
  Lo que escribes la reemplaza y `.txt` se queda. El nombre de una carpeta se selecciona entero.
- **Enter** renombra; con el nombre sin cambios no hace nada. Cambiar solo mayúsculas (`leeme.md` → `LEEME.md`)
  también es renombrar.
- Un nombre que no se puede usar (vacío, con `/`, o en Windows terminado en punto o espacio) se vuelve a preguntar,
  con el motivo bajo el campo.
- **Un nombre que ya existe se rechaza**, nunca se sobrescribe, y el informe lo dice.
- El cursor queda sobre la entrada renombrada, y si el otro panel estaba dentro de una carpeta renombrada, la sigue.
- Ctrl+Z (⌘Z) le devuelve el nombre anterior.

Se puede renombrar en tu disco y en servidores, no dentro de archivos comprimidos. En memorias USB con formato FAT o
exFAT, cambiar solo mayúsculas se rechaza con "Otra cosa ya tiene ese nombre."; renombra pasando por otro nombre.

## Borrar: papelera o definitivo

- **F8 envía la selección a la papelera** ("¿Enviar 3 elementos a la papelera?"). Enter confirma. Se puede deshacer.
  - En macOS usa la Papelera del Finder. En Linux usa la papelera del escritorio (el estándar de freedesktop.org), la
    misma que muestra tu gestor de archivos.
  - **En Windows todavía no se usa la Papelera de reciclaje.** F8 ofrece entonces borrar definitivamente (ver abajo).
  - En un servidor, en una unidad externa sin papelera u otro lugar que no la tenga, F8 también ofrece borrar
    definitivamente, solo las entradas que no pudieron ir a la papelera.
- **Mayús+F8 borra definitivamente**, sin pasar por la papelera. No se puede deshacer. Por seguridad, la opción por
  defecto es **Cancelar**: Enter no lo confirma, hay que pulsar **Borrar definitivamente**.

## Cuando un nombre ya existe

Si en la carpeta de destino ya hay una entrada con el mismo nombre, el diálogo **Ya existe** muestra los dos archivos,
con tamaño y fecha (**Existente** y **Entrante**), y ofrece:

| Opción | Qué pasa |
|---|---|
| **Sobrescribir** | El archivo entrante reemplaza al existente |
| **Sobrescribir si es más antiguo** | Reemplaza solo si el existente es más antiguo que el entrante |
| **Omitir** | Deja ese archivo como está (es lo que elige Enter) |
| **Conservar ambos** | Copia el entrante con otro nombre libre |
| **Cancelar operación** | Se detiene ahí |

Marca **Aplicar a todos los conflictos** para usar la misma respuesta en el resto de la operación.

Una carpeta que se encuentra con otra del mismo nombre se fusiona con ella. Un archivo nunca se sobrescribe con una
carpeta, ni una carpeta con un archivo.

Las copias se escriben con un nombre temporal y solo toman su nombre real al terminar. Una copia cancelada o fallida
nunca deja un archivo a medio escribir con el nombre real.

## Progreso y cancelación

Mientras corre una operación, una franja sobre las teclas de función muestra qué está haciendo (**Copiando**,
**Moviendo**…), una barra de progreso, cuántos archivos van y la ruta actual. Primero cuenta lo que tiene que hacer
(**Contando…**) y después trabaja. **Cancelar** la detiene; lo que ya se hizo queda hecho y se puede deshacer.

Las operaciones corren una tras otra, en el orden en que las empezaste. Mientras tanto puedes seguir navegando.

Si cierras la aplicación con una operación en curso, pregunta antes: **Cancelar y salir** detiene la operación sin dejar
nada a medias y cierra. Por defecto (Enter) la operación sigue.

## Cuando algo sale mal

Si una operación no pudo con todas las entradas, un informe lista cada problema en su propia línea: las entradas que
fallaron (por ejemplo "Permiso denegado." o "No hay espacio suficiente en el destino."), las que quedaron sin tocar y
los cambios que no se pudieron deshacer. Si se pierde la conexión con un servidor, la operación se detiene y el informe
lo dice arriba.

## Deshacer

Ctrl+Z (⌘Z) deshace la operación más reciente. Púlsalo otra vez para deshacer la anterior, hasta 32 operaciones hacia
atrás. El botón **Deshacer** de la barra de herramientas se ve gris cuando no hay nada que deshacer.

Deshacer:

- borra las copias que hizo (solo si no cambiaron desde entonces),
- devuelve a su lugar lo que se movió y su nombre anterior a lo que se renombró,
- quita las carpetas que creó si siguen vacías,
- recupera de la papelera lo que se envió ahí.

Dos cosas no se pueden deshacer, y el informe lo dice cuando pasa: **sobrescribir un archivo** (el reemplazado no se
guarda) y el **borrado definitivo**.

Deshacer no toca nada que haya cambiado después de la operación: esas entradas quedan como están y se listan.
