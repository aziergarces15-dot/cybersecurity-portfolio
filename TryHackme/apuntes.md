# TryHackMe — Fundamentos y Reconocimiento Web

Documentación de los primeros módulos gratuitos completados en TryHackMe antes de continuar mi formación en plataformas gratuitas (**OverTheWire** y **Cisco Networking Academy**).

## 1. Enfoque Ofensivo: Enumeración de Directorios Web

El objetivo de la seguridad ofensiva es adoptar la perspectiva de un atacante para identificar vulnerabilidades antes de que sean explotadas.

En el primer laboratorio práctico se utilizó la herramienta **DIRB** (`dirb`) para descubrir rutas y directorios ocultos en un servidor web mediante diccionarios (*brute force* de URLs):

```bash
dirb [http://fakebank.thm](http://fakebank.thm)
```

### Salida obtenida

```text
DIRB v2.22
By The Dark Raver

---- Scanning URL: [http://fakebank.thm/](http://fakebank.thm/) ----

+ [http://fakebank.thm/bank-transfer](http://fakebank.thm/bank-transfer) (CODE:200|SIZE:4663)
+ [http://fakebank.thm/images](http://fakebank.thm/images) (CODE:301|SIZE:179)

END_TIME: Tue, Dec 01, 2026, 14:59:24
DOWNLOADED: 4610 - FOUND: 2
```

* **`CODE: 200`:** Recurso accesible directamente (`/bank-transfer`), lo que permite identificar funcionalidades internas expuestas.
* **`CODE: 301`:** Redirección permanente hacia un directorio existente (`/images`).

## 2. Enfoque Defensivo

Desde la perspectiva defensiva, se analiza el comportamiento de un posible atacante (velocidad, sigilo o combinación de ambos) para aplicar contramedidas, tales como:

* Detección de patrones de escaneo automatizado en los registros (*logs*).
* Limitación de tasa de peticiones (*rate limiting*) para ralentizar o bloquear ataques de fuerza bruta.
* Restricción adecuada de acceso a rutas administrativas o sensibles.

## 3. Perfil de Rol

* **Resultado del test vocacional de TryHackMe:** *Incident Responder*
  > "Incident responders investigate active threats, contain damage and help organisations recover quickly."

---

## Transición de estudio

Al alcanzar el límite de contenido gratuito en la plataforma, continué mi práctica de terminal Linux en **OverTheWire (Bandit)** (avanzando con `ls`, `cd`, `cat`, `file`, `du`, `find` y `grep`) y mi formación estructurada en **Cisco Networking Academy**.