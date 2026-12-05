[English](Languages) · **Español**

# Idiomas

TekiumCommander incluye **inglés** y **español**.

## Elegir el idioma

Usa la lista de idiomas de la franja superior de la ventana principal. El cambio es inmediato, sin reiniciar, y se
recuerda.

- **Como el sistema** (la primera opción, y la de por defecto) sigue el idioma de tu sistema. Si no hay traducción para
  él, la aplicación usa inglés.
- Si eliges un idioma, se mantiene aunque después cambie el idioma de tu sistema. Elige **Como el sistema** para volver
  a seguir al sistema.

El idioma solo cambia los textos de la interfaz. Los números, las fechas, los tamaños y el orden de los nombres siguen
siempre el **formato regional** de tu sistema, como en el Finder o el Explorador, así que cambiar de idioma nunca
reordena un panel.

Los atajos de teclado, las rutas y las direcciones de servidor son los mismos en todos los idiomas.

## Agregar o corregir una traducción

Las traducciones son archivos de texto en formato gettext `.po`, uno por idioma, con el código del idioma como nombre:
`es.po`, `fr.po`, `pt-BR.po`. La aplicación los lee al arrancar, así que **agregar un idioma no requiere compilar la
aplicación de nuevo**.

1. Descarga [`lang/en.po`](https://github.com/mchinchilla/TekiumCommander/blob/main/lang/en.po) del repositorio. El
   inglés es la referencia: cada texto tiene ahí su entrada.
2. Guarda una copia con el nombre de tu idioma, por ejemplo `fr.po`.
3. En la cabecera del principio, pon en `Language:` el código de tu idioma, y en `Plural-Forms:` la regla de tu idioma
   (las reglas estándar de gettext, que siguen CLDR; hay idiomas con 3, 4 o 6 formas de plural).
4. En cada entrada, escribe la traducción en `msgstr`. Deja `msgctxt` y `msgid` como están: `msgctxt` es la clave que
   busca la aplicación. Las entradas con plural tienen `msgstr[0]`, `msgstr[1]`…, uno por cada forma de plural de tu
   idioma.
5. Conserva en la traducción los marcadores como `{0}` y `{1}`: ahí van nombres, números o rutas.
6. Pon el archivo en la carpeta `lang` dentro de tu [carpeta de datos](Instalacion#carpeta-de-datos) (créala si no
   existe) y vuelve a abrir TekiumCommander. Tu idioma aparece en la lista.

Conviene saber:

- Un archivo en la carpeta `lang` de tus datos reemplaza al incluido con el mismo nombre, así que puedes corregir el
  español incluido sin reinstalar.
- Un texto que falta en una traducción aparece en inglés; el resto del archivo sigue funcionando.
- Un archivo regional recurre a su idioma: con `es-MX` elegido y sin `es-MX.po`, se usa `es.po`.
- La interfaz está preparada para idiomas de derecha a izquierda como el árabe o el hebreo: la disposición se refleja,
  mientras que las rutas, los tamaños y las fechas conservan su propia dirección.
- Los editores de gettext como Poedit sirven para estos archivos.

Para compartir una traducción con todos, abre un pull request que agregue `lang/<código>.po` al repositorio, o adjunta
el archivo a un issue.
