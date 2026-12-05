[English](Remote-Servers) · **Español**

# Servidores remotos (SFTP)

TekiumCommander se conecta a cualquier servidor que ofrezca SFTP, es decir, a cualquier servidor al que puedas entrar
con `ssh`. Un panel en un servidor funciona como un panel en tu disco: recorrer, ordenar, filtrar, ver archivos con F3,
copiar y mover en los dos sentidos, crear carpetas y borrar.

## Conectarse

Haz clic en la barra de ruta de un panel, escribe la dirección del servidor y pulsa Enter:

```
sftp://usuario@servidor:puerto/ruta
```

- `usuario` es opcional: sin él, se usa tu nombre de usuario en esta computadora.
- `:puerto` es opcional: sin él, se usa el puerto 22.
- `/ruta` es la carpeta que se abre, por ejemplo `/home/ana` o `/var/www`.

Ejemplos: `sftp://example.org/srv`, `sftp://ana@example.org/home/ana`, `sftp://ana@192.168.1.20:2222/datos`.

**Una dirección nunca lleva contraseña.** Si escribes una, la aplicación rechaza la dirección; la contraseña se pide
cuando hace falta. Las mismas direcciones sirven como destino de una copia o un movimiento (F5, F6), así que puedes
copiar directo a un servidor.

Para volver a tu disco, retrocede en el historial con Alt+← (⌥←), o escribe `file://` seguido de la ruta local, por
ejemplo `file:///Users/ana`. Una ruta escrita sin `file://` mientras estás en un servidor se toma como una ruta de ese
servidor.

## La clave del servidor

La primera vez que te conectas a un servidor, la aplicación comprueba su identidad:

- Si el servidor ya está en tu `~/.ssh/known_hosts` (el archivo que usa OpenSSH), se confía en él sin preguntar.
- Si no, el diálogo **Servidor desconocido** muestra la huella de su clave. Confía en ella solo si coincide con la que
  te dio quien administra el servidor:
  - **Confiar y recordar**: confiar ahora y en las conexiones siguientes;
  - **Confiar esta vez**: confiar solo en esta conexión; la próxima vez se vuelve a preguntar;
  - **No conectar**.

  Enter y Esc eligen **No conectar**; confiar siempre pide un clic.
- **Si un servidor conocido presenta otra clave**, la conexión se rechaza sin preguntar: "La clave del servidor cambió
  desde que se confió en ella. Podría haber alguien en medio, así que se rechazó la conexión." Si el cambio es
  esperado (el servidor se reinstaló), borra su línea vieja de `~/.ssh/known_hosts`, o de la lista propia de la
  aplicación descrita abajo, y vuelve a conectarte.

Las claves que aceptas se guardan en una lista propia de la aplicación, en tu
[carpeta de datos](Instalacion#carpeta-de-datos), nunca en los archivos de OpenSSH.

## Iniciar sesión

La aplicación prueba, en este orden, como OpenSSH:

1. Las claves de tu **ssh-agent** (macOS y Linux, a través de `SSH_AUTH_SOCK`). Las claves privadas nunca salen del
   agente.
2. Tus archivos de clave `~/.ssh/id_ed25519`, `~/.ssh/id_ecdsa` y `~/.ssh/id_rsa`. Si una clave tiene frase de paso,
   se pide una vez.
3. Una **contraseña**, en el diálogo **Iniciar sesión**. Una contraseña equivocada se vuelve a pedir, hasta tres veces.

Las contraseñas y frases de paso se guardan solo en memoria, hasta que cierras la aplicación, así que reconectar no
vuelve a preguntar. Nunca se escriben en el disco.

## Conviene saber

- **Muchos archivos pequeños** se transfieren hasta 16 a la vez, lo que hace las copias mucho más rápidas con
  servidores lejanos.
- **Los servidores no tienen papelera.** F8 en un servidor ofrece borrar definitivamente.
- **Un archivo comprimido en un servidor** se abre con Enter como cualquier otro, y puedes empaquetar o desempaquetar
  en una carpeta del servidor.
- **Enter sobre un archivo de un servidor** todavía no lo abre con una aplicación local. Míralo con F3 o cópialo antes
  a tu disco.
- **Si se cae la conexión**, el panel dice "Se perdió la conexión con el servidor." Una operación en curso se detiene
  ahí y su informe lo dice; nada queda a medio escribir con su nombre real. Lo siguiente que hagas vuelve a conectar.
- **Las pestañas en servidores se recuerdan.** La pestaña visible se reconecta al abrir la aplicación, y las demás
  cuando las muestras; en ese momento puede volver a pedirse una contraseña.

## Todavía no disponible

- `~/.ssh/config`: no se usan los alias de servidor ni los usuarios, puertos o claves que define. Escribe la dirección
  completa.
- Códigos de un solo uso y otras preguntas del servidor además de la contraseña (inicio de sesión en dos pasos).
- En Windows, la tubería con nombre del agente de OpenSSH. El agente solo se usa si `SSH_AUTH_SOCK` apunta a un socket
  Unix; los archivos de clave y las contraseñas funcionan como siempre.
- Certificados y llaves de seguridad físicas (claves `sk-`).
- Otros protocolos como FTP, SMB o WebDAV.

## Mensajes que puedes ver

| Mensaje | Qué significa |
|---|---|
| No se puede contactar con el servidor. | Nombre o puerto equivocado, sin red, o un cortafuegos en medio |
| El servidor no aceptó el inicio de sesión. | No se aceptó ninguna de tus claves ni contraseñas |
| No se confió en la clave del servidor, así que no se le envió nada. | Elegiste **No conectar** |
| La clave del servidor cambió desde que se confió en ella… | Ver [La clave del servidor](#la-clave-del-servidor) |
| Ningún módulo instalado se conecta a servidores de este tipo. | La dirección no empieza con `sftp://` |
