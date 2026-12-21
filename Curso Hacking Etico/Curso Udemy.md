En este curso de Hacking Ético y Ciberseguridad para Principiantes se introducira al estudiante a la seguridad informática y la protección contra los ataques cibernéticos. Los estudiantes aprenderán las técnicas y herramientas mas utilizadas por los hackers para comprometer computadoras y robar contraseñas.

El curso se enfocará en el uso de la distribución de Kali Linux para llevar a cabo los ataques en un ambiente controlado.

El curso también incluirá un enfoque en la ciberseguridad defensiva y las técnicas de protección que se pueden utilizar para defenderse de los ataques cibernéticos. Se enseñarán técnicas para proteger la información de los usuarios y organizaciones, incluyendo las redes sociales, contra el phishing, la ingeniería social y el malware.

En resumen, los participantes aprenderán sobre:

Hacking Ético y Penetration Testing

Kali Linux y sus herramientas

Identificación y explotación de fallos de seguridad

Ciberseguridad defensiva y técnicas de protección

Ataques de Malware, Uso de Troyanos y Backdoors para comprometer sistemas.

Hacking Etico hacia Redes sociales, uso de tecnicas como el Phishing y cómo protegerse.

Este curso es ideal para cualquier persona interesada en aprender sobre la seguridad informática y la protección contra los ataques informaticos, sin importar su nivel de conocimiento previo. Al completar el curso, los estudiantes tendrán un conocimiento basico sobre las técnicas y herramientas mas utilizadas por los cibercriminales para atacar sistemas.

Lo que aprenderás
Aprenderás sobre el Hacking Ético, Ciberseguridad, Seguridad Informática y Pentesting
Aprenderás a Sustraer información de una PC Infectada por Troyanos
Aprenderas como los Hackers Realizan Ataques a Cualquier Cuenta de Red Social (Facebook, Instagram, Gmail)
Aprenderas a como Crear Troyanos e Infectar Dispositivos
Aprenderás a Espiar y Controlar dispositivos con Malware y Troyanos
Como hacer Campañas de phishing
Medidas de seguridad para los sistemas informaticos
Aprenderás Seguridad Informática
Ciberespionaje

Despues de toda esa descripción de lo que es acerca del curso, empezaremos recalcando lo importante
acerca del curso

# Hacking etico a redes sociales
Lo primero a destacar es el como nos pueden robar las contraseñas, como atacan, en el video muestran un repo https://github.com/htr-tech/zphisher el cual es una herramienta con paginas de rrss u otras y enseñan a como usar esta herramienta. Luego para camuflar el link usando el repo https://github.com/jaykali/maskphish, instalamos la herramienta y se puede "camuflar" el link.

Tambien nos enseñan beef framework que es una herramienta para tomar control sobre el navegador, con 
sudo apt install beef-xxs la instalamos, y lo que hace es que ejecuta un script malicioso a la hora de entrar al link, la apk funciona de modo que nos da muchas opciones en las que podemos capturar la información que queremos sacar de la victima, o incluso mandarle anuncios o cosas  parecidas para redirigirlo a que descargue algo y puede ser perfectamente un malware

# Hacking etico a computadores: Troyanos

Empezando podemos controlar una computadora con la herramienta https://gitlab.com/kalilinux/packages/koadic clonando el repo, luego instalando los requerimentos de esta pip3 install -r requerimens.txt (en el repo igual aparece como se ejecuta), luego usamos use stager/js/mshta, luego info, y verificamos que la ip sea la misma ejecutando ifconfig en otra pestaña de la terminal, ejecutamos run, nos dara como un link, eso lo tenemos que ejecutar en la terminal de windows de la victima