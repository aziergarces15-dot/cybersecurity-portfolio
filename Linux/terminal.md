# Terminal de Linux: La carpeta raíz (`/`)

Dato importante para entender la terminal de Linux: todo parte desde la *carpeta raíz* (`/`)

## qur hay dentro de la carpeta raiz (`/`)?

Si ejecutamos:

```bash
ls /
```

Encontraremos carpetas estandar del sistema, cada una con un propósito específico:

- `/home`: Aquí están las carpetas personales de cada usuario (por ejemplo, `/home/tu_usuario`), donde guardas tus documentos, descargas e imágenes.
- `/bin` y `/usr`: Contienen los programas, aplicaciones y comandos básicos del sistema como `cd`, `ls` y `pwd`.
- `/etc`: Guarda los archivos de configuración de todo el sistema y de los programas instalados.
- `/dev`: Representa los dispositivos físicos conectados a tu equipo (discos duros, teclado, ratón, USB) tratados como si fueran archivos.
- `/media` o `/mnt`: Es donde suelen aparecer los discos externos o memorias USB cuando los conectas.
- `/root`: Es la carpeta personal exclusiva del superusuario (el administrador del sistema), distinta de `/`.