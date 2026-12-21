# Terminal de Linux: La carpeta raíz (`/`)

Dato importante para entender la terminal de Linux: todo parte desde la *carpeta raíz* (`/`)

## que hay dentro de la carpeta raiz (`/`)?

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

# Comandos de la terminal de linux y que hacen
## La gran mayoria ya los aprendi, solo los anoto para tenerlos anotados

Navegación y directorios

• pwd. Muestra la ruta exacta de la carpeta en la que te encuentras actualmente.
• ls. Lista los archivos y carpetas dentro del directorio actual (usa ls -a para ver ocultos y ls -l para ver detalles).
• cd. Cambia de directorio (por ejemplo, cd Documentos entra a esa carpeta y cd .. sube un nivel).
• mkdir. Crea una carpeta nueva (mkdir proyectos)

Gestión de archivos

• touch. Crea un archivo vacío nuevo (touch notas.txt).
• cp. Copia archivos o carpetas de un lugar a otro (cp origen destino).
• mv. Mueve archivos o carpetas, y también sirve para cambiarles el nombre (mv viejo.txt nuevo.txt).
• rm. Elimina archivos de forma permanente (usa rm -r carpeta para borrar una carpeta con todo su contenido)

Lectura y edición de texto

• cat. Muestra todo el contenido de un archivo directamente en la pantalla.
• less. Abre archivos largos página por página para leerlos con comodidad (se sale presionando la tecla q).
• grep. Busca palabras o patrones de texto específicos dentro de uno o varios archivos.
• nano. Abre un editor de texto sencillo directamente dentro de la terminal para modificar archivos


Sistema, permisos y utilidad

• sudo. Ejecuta un comando con permisos de administrador (superusuario).
• chmod. Modifica los permisos de lectura, escritura o ejecución de un archivo o programa.
• man. Abre el manual de instrucciones oficial de cualquier comando (man ls).
• clear. Limpia todo el texto acumulado en la pantalla de la terminal.
• top / htop. Muestra en tiempo real los programas en ejecución y el consumo de memoria y procesador.