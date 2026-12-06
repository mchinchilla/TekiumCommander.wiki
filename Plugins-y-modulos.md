[English](Plugins) · **Español**

# Plugins y módulos

Buena parte de lo que hace TekiumCommander viene de plugins (la aplicación también los llama módulos) que se incluyen
con ella:

| Plugin | Qué agrega |
|---|---|
| Archivos comprimidos | Abrir `.zip`, `.7z`, `.rar` y archivos tar; empaquetar en ZIP, TAR, TAR.GZ y TAR.BZ2 |
| SFTP | Servidores `sftp://` |
| Visor de texto | F3 sobre archivos de texto |
| Visor de imágenes | F3 sobre PNG, JPEG, GIF, BMP, WebP e ICO |
| Visor de PDF | F3 sobre documentos PDF |
| Visor de Word | F3 sobre `.docx` |
| Visor de Markdown | F3 sobre `.md` |
| Visor de hojas de cálculo | F3 sobre `.xlsx` |
| Visor de presentaciones | F3 sobre `.pptx` |

No tienes que hacer nada con ellos: vienen en todas las descargas.

## Cómo se comportan

- **Se cargan justo después de que aparece la ventana**, así que nunca retrasan el arranque. Hasta que cargan
  (normalmente una fracción de segundo), Enter sobre un archivo todavía no hace nada (hasta entonces no se reconocen los
  comprimidos), y una pestaña guardada dentro de un comprimido o en un servidor muestra una
  carpeta local. En cuanto cargan los plugins, la pestaña vuelve a donde estaba.
- **Solo actúan sobre lo que les toca.** El plugin de archivos comprimidos no hace nada hasta que abres uno, y un visor
  solo lee el archivo sobre el que pulsas F3.
- **Cada plugin está aislado.** Uno que no puede cargarse se salta, y el resto de la aplicación funciona sin él.

Cuando la aplicación necesita un plugin que no está (porque se quitó o no pudo cargarse), aparecen mensajes como
"Ningún módulo instalado puede abrir ubicaciones …" o "Ningún visor instalado puede mostrar este archivo."

## Agregar un plugin

Los plugins son carpetas. Además de los incluidos junto al programa, la aplicación carga plugins de la carpeta
`plugins` dentro de tu [carpeta de datos](Instalacion#carpeta-de-datos), una subcarpeta por plugin.

- Un plugin ahí con la misma identidad que uno incluido no se carga: el código incluido siempre tiene prioridad.
- Un plugin debe estar compilado para la interfaz de plugins de tu copia de la aplicación. Esa interfaz todavía está en
  la versión 0.x y cambia seguido, así que se rechaza un plugin compilado para otra versión.

Todavía no hay un catálogo ni un administrador de plugins en la aplicación. Escribir plugins es un tema para
desarrolladores: ver el [repositorio](https://github.com/mchinchilla/TekiumCommander) y sus documentos de diseño.
