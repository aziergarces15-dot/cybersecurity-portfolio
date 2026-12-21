Tryhackme  /Estos son todos mis apuntes de los que ire aprendiendo todo por niveles/

Ofensivo:
La idea principal es pensar como un atacante, para poder prevenir incidentes
Empezando por el primer nivel que seria piratiar una web encontrando paginas ocultas,
siendo la primera herramienta a utilizar Dirbuster
dirb httP://fakebank.thm (url)
ejecución:
dirb http://fakebank.thm
-----------------
DIRB v2.22
By The Dark Raver
-----------------

---- Scanning URL: http://fakebank.thm/ ----

+ http://fakebank.thm/bank-transfer (CODE:200|SIZE:4663)
+ http://fakebank.thm/images (CODE:301|SIZE:179)

-----------------
END_TIME: Tue, Dec 01, 2026, 14:59:24
DOWNLOADED: 4610 - FOUND: 2

Entonces con las otras paginas vistas en +, podemos hacer a ellas

defensiva:
En la parte defensiva generalmente pensamos en como puede atacar un hacker, este puede ser astuto y rapido,
o silencioso, o ambas. En las paginas web si se detecta a algún hacker se puede tomar varias tecnicas
para detenerlo, relantizar la rapidez con la que se puede acceder a las paginas, etc.

haciendo un test de tryhackme sobre el rol que cumpliria me salio
Incident Responder
Incident responders investigate active threats, contain damage and help organisations recover quickly.

resulto que tryhackme ahora me pide pagar, me cambie a una pagina llamada OverTheWire que te enseña  a moverte en la terminal,
tengo pensado terminar esto lo antes posible, tiene 34 niveles, voy en el 6 y lo que he usado es ls , cd ,
cat , file , du , find , grep, lo nuevo que aprendi es, file, du, find, grep, du para 
tamano del archivo, find para encontrar, grep que busca lineas de texto que coincidan y
file que es que tipo de archivo es
