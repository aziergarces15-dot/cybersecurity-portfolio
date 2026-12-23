# Curso: Hacking Ético y Ciberseguridad para Principiantes
## Descripción general

Introducción a la seguridad informática y al *pentesting* utilizando **Kali Linux** en un laboratorio controlado. El curso aborda de forma básica cómo operan ataques comunes (phishing, ingeniería social, malware, troyanos y *backdoors*) y cómo proteger sistemas, cuentas y organizaciones frente a estas amenazas.

**Temas principales:**
- Fundamentos de Hacking Ético, *Pentesting* y ciberseguridad defensiva.
- Uso básico de Kali Linux y herramientas de auditoría.
- Phishing, ingeniería social y ataques hacia redes sociales.
- Conceptos de malware, troyanos, *backdoors* y control remoto.
- Medidas de protección y mitigación.

---

## 1. Hacking ético a redes sociales

En esta sección se analiza cómo se ejecutan ataques de **phishing** y manipulación de navegadores para robar credenciales o redirigir a la víctima hacia contenido malicioso.

- **Zphisher** ([github.com/htr-tech/zphisher](https://github.com/htr-tech/zphisher)): Herramienta que genera páginas clonadas de redes sociales y otros servicios para simular campañas de phishing en entornos de prueba.
- **MaskPhish** ([github.com/jaykali/maskphish](https://github.com/jaykali/maskphish)): Utilidad que permite enmascarar o camuflar la apariencia de un enlace para que parezca legítimo.
- **BeEF (Browser Exploitation Framework):** Framework enfocado en la explotación de navegadores web mediante un script malicioso inyectado cuando el usuario accede a un enlace. Permite interactuar con la sesión del navegador, capturar información, mostrar avisos o redirigir al usuario hacia descargas potencialmente maliciosas.

Instalación en Kali Linux:
```bash
sudo apt install beef-xss
```

---

## 2. Hacking ético a computadores: Troyanos

Se aborda el uso de frameworks de post-explotación para establecer control remoto sobre equipos Windows en laboratorio.

- **Koadic** ([gitlab.com/kalilinux/packages/koadic](https://gitlab.com/kalilinux/packages/koadic)): Framework que utiliza scripts de Windows (COM/JScript/VBScript) para ejecutar *stagers* y obtener control de la máquina objetivo.

**Flujo básico visto en clase:**
1. Clonar el repositorio e instalar sus dependencias:
   ```bash
   pip3 install -r requirements.txt
   ```
2. Dentro de la herramienta, seleccionar el *stager* y revisar su configuración:
   ```bash
   use stager/js/mshta
   info
   ```
3. Verificar que la IP configurada coincida con la de la máquina atacante (`ifconfig` en otra terminal).
4. Ejecutar `run` para generar el enlace/comando que el equipo objetivo ejecutaría en su terminal de Windows.

---

## Reflexión: ¿Cuál es el verdadero propósito del hacking ético?

Hasta ahora, gran parte de lo que he visto en el curso se enfoca en usar herramientas puntuales (phishing, cortes de red, control remoto, etc.). Aunque sirve como primera noción para saber qué tipos de ataques existen, aprender solo a ejecutar herramientas no es el objetivo real de la ciberseguridad.

El verdadero propósito del hacking ético es **simular ataques reales con autorización**, para detectar vulnerabilidades antes que un atacante malicioso, evaluar su impacto y **proponer cómo corregirlas** (el valor real está en el análisis y el reporte, no solo en "entrar").

**Qué me llevo para mi enfoque defensivo:**
- Las herramientas cambian o quedan obsoletas rápido; lo que realmente importa son los **fundamentos** (redes, Linux, HTTP, permisos) y la **metodología**.
- Conocer el lado ofensivo me sirve como un "traductor": si entiendo cómo y por qué funciona un ataque, sabré mejor qué monitorear, detectar y mitigar al momento de defender.

