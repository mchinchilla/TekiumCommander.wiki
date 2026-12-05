[English](Installation) · **Español**

# Instalación

Cada versión se publica en la [página de Releases](https://github.com/mchinchilla/TekiumCommander/releases/latest).
Las versiones se arman automáticamente a partir del código cuando se marca una versión nueva, para los tres sistemas a
la vez.

## Qué archivo descargar

| Sistema | Archivo | Notas |
|---|---|---|
| macOS (cualquier Mac) | Instalador universal, `.pkg` | Instala la versión para Apple Silicon o para Intel, la que tu Mac necesite |
| macOS (Apple Silicon) | `.zip` con la aplicación | Descomprímelo y arrastra `TekiumCommander.app` a donde quieras |
| macOS (Apple Silicon) | Instalador `.pkg` | Instala en `/Applications` |
| Windows x64 o Arm64 | `Setup.exe` | Instala solo para tu usuario, sin permisos de administrador |
| Windows x64 o Arm64 | `.zip` portable | Descomprímelo donde quieras y ejecuta `TekiumCommander.exe` |
| Linux x64 o arm64 | `.AppImage` | Un solo archivo: dale permiso de ejecución y ábrelo |

Elige el archivo de tu procesador: **x64** para Intel y AMD, **arm64** para Apple Silicon, Snapdragon y otras máquinas
ARM.

## macOS

Requiere macOS 14 (Sonoma) o posterior.

**Con el instalador (`.pkg`):** ábrelo y sigue los pasos. Instala TekiumCommander en `/Applications` y lo abre al
terminar.

**Con el `.zip`:** descomprímelo y mueve `TekiumCommander.app` a `/Applications` o a cualquier carpeta tuya. Una copia
en una carpeta tuya puede actualizarse sola sin pedir la contraseña de administrador.

### La primera vez que la abres

La aplicación está firmada ad hoc, no con un Developer ID de Apple, y no está notarizada. Por eso macOS la bloquea la
primera vez, tanto la aplicación del `.zip` como el instalador `.pkg`. Para permitirla una vez:

1. Ábrela. macOS avisa que no puede verificar la aplicación y no la abre: cierra ese aviso.
2. Ve a **Ajustes del Sistema › Privacidad y seguridad**, baja hasta el aviso sobre TekiumCommander y pulsa
   **Abrir igualmente**. Confirma con tu contraseña si te la pide.

En macOS 14 también puedes hacer Control-clic (o clic derecho) sobre la aplicación en el Finder y elegir **Abrir**.

Si prefieres la Terminal, quitar la marca de cuarentena tiene el mismo efecto:

```bash
xattr -dr com.apple.quarantine /Applications/TekiumCommander.app
```

Después de eso la aplicación se abre normalmente, y las actualizaciones que descarga ella misma no se vuelven a
bloquear.

## Windows

**Con `Setup.exe`:** ejecútalo. La aplicación se instala para tu usuario en `%LocalAppData%\TekiumCommander`, sin
permisos de administrador.

**Portable:** descomprime el `.zip` donde quieras (también sirve una memoria USB) y ejecuta `TekiumCommander.exe`
desde esa carpeta.

El instalador y el programa todavía no tienen firma de código, así que SmartScreen puede mostrar "Windows protegió su
PC". Pulsa **Más información** y después **Ejecutar de todas formas**.

## Linux

Descarga el `.AppImage` de tu arquitectura, dale permiso de ejecución y ábrelo:

```bash
chmod +x TekiumCommander-*.AppImage
./TekiumCommander-*.AppImage
```

Un AppImage no se instala, así que no se agrega solo al menú de aplicaciones. Herramientas como AppImageLauncher o
Gear Lever pueden hacerlo por ti.

La aplicación dibuja su ventana con X11; en un escritorio Wayland funciona a través de XWayland.

## Empezar en una carpeta

Puedes indicar una carpeta al abrir la aplicación, por ejemplo desde una terminal:

```bash
TekiumCommander ~/Proyectos
```

Esa carpeta se abre en el panel izquierdo. Sin ninguna, la aplicación vuelve a abrir las pestañas que tenías la última
vez que la cerraste.

## Actualizaciones

Las copias instaladas se actualizan solas desde las Releases de GitHub:

- Como mucho una vez al día, después de abrirse la ventana, la aplicación busca una versión nueva y la descarga en
  segundo plano.
- Cuando está lista, una franja en la parte de abajo de la ventana dice **La versión X está lista para instalarse.**
  Pulsa **Reiniciar ahora**, o simplemente sigue trabajando: la actualización se instala al cerrar TekiumCommander.
- **Reiniciar ahora** espera mientras corre una copia, un movimiento o un borrado, para no cortar ninguna operación a
  la mitad.
- En [Configuración](Configuracion) › **Actualizaciones** puedes apagar la búsqueda diaria o buscar en el momento.

El AppImage y la aplicación del `.zip` de macOS también se actualizan solos, siempre que tu usuario pueda escribir en
el archivo o la carpeta donde están. Una copia instalada para todos los usuarios (el `.pkg` en `/Applications`) puede
necesitar la contraseña de administrador para actualizarse.

Una copia que no se instaló desde un paquete publicado (por ejemplo, una compilada desde el código con `dotnet run`)
no puede actualizarse sola, y Configuración lo dice.

## Carpeta de datos

Tu configuración, las pestañas y el lugar de la ventana que se recuerdan, las claves de servidor aceptadas, y los
idiomas o plugins que agregues tú mismo viven en una carpeta tuya, separada del programa. Actualizar o desinstalar la
aplicación no la toca.

| Sistema | Carpeta |
|---|---|
| macOS | `~/Library/Application Support/TekiumCommander` |
| Windows | `%APPDATA%\TekiumCommander` |
| Linux | `$XDG_DATA_HOME/TekiumCommander`, por defecto `~/.local/share/TekiumCommander` |

La configuración está en el archivo `settings.json` de esa carpeta.

## Desinstalar

- **macOS:** mueve `TekiumCommander.app` a la Papelera.
- **Windows:** desinstálala desde **Configuración › Aplicaciones** (instalador), o borra su carpeta (portable).
- **Linux:** borra el AppImage.

Para borrar también tu configuración, borra la carpeta de datos indicada arriba.
