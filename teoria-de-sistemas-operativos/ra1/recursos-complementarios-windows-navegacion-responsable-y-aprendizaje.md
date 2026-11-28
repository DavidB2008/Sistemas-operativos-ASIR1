# Recursos complementarios: Windows, navegación responsable y aprendizaje

Esta página reúne recursos adicionales para RA1 que sirven como consulta práctica, especialmente para reconocer comandos de Windows, aprender a buscar información técnica y utilizar Internet de forma responsable.

## 1. Comandos de Windows

Windows permite administrar el equipo tanto mediante la interfaz gráfica como desde una terminal. La consola (CMD) y PowerShell permiten ejecutar instrucciones, consultar información, solucionar problemas y automatizar tareas.

### Comandos básicos de archivos y carpetas

| Comando        | Función                                      | Ejemplo                     |
| -------------- | -------------------------------------------- | --------------------------- |
| `dir`          | Muestra el contenido de una carpeta.         | `dir`                       |
| `cd`           | Cambia de directorio.                        | `cd C:\\Users`              |
| `cd ..`        | Sube al directorio anterior.                 | `cd ..`                     |
| `mkdir` o `md` | Crea una carpeta.                            | `mkdir Pruebas`             |
| `rmdir` o `rd` | Elimina una carpeta.                         | `rmdir Pruebas`             |
| `copy`         | Copia archivos.                              | `copy notas.txt D:\\Copia`  |
| `move`         | Mueve archivos o carpetas.                   | `move notas.txt D:\\Copia`  |
| `ren`          | Cambia el nombre de un archivo.              | `ren notas.txt apuntes.txt` |
| `del`          | Elimina archivos.                            | `del temporal.txt`          |
| `type`         | Muestra el contenido de un archivo de texto. | `type notas.txt`            |
| `cls`          | Limpia la pantalla de la consola.            | `cls`                       |
| `echo`         | Escribe texto o lo redirige a un archivo.    | `echo Hola`                 |

### Consultas del sistema y procesos

| Comando      | Función                                               |
| ------------ | ----------------------------------------------------- |
| `systeminfo` | Muestra información detallada del sistema y hardware. |
| `hostname`   | Muestra el nombre del equipo.                         |
| `whoami`     | Indica el usuario actual.                             |
| `tasklist`   | Lista los procesos en ejecución.                      |
| `taskkill`   | Finaliza un proceso (puede requerir permisos).        |
| `ver`        | Muestra la versión de Windows.                        |
| `help`       | Muestra comandos disponibles o ayuda.                 |
| `where`      | Busca la ubicación de un ejecutable.                  |

### Comandos de red

| Comando    | Función                                           | Ejemplo                |
| ---------- | ------------------------------------------------- | ---------------------- |
| `ipconfig` | Consulta la configuración IP.                     | `ipconfig /all`        |
| `ping`     | Comprueba la conectividad con un destino.         | `ping 8.8.8.8`         |
| `tracert`  | Muestra el recorrido aproximado hasta un destino. | `tracert example.com`  |
| `nslookup` | Consulta la resolución DNS.                       | `nslookup example.com` |
| `netstat`  | Muestra conexiones y puertos de red.              | `netstat -ano`         |

### Mantenimiento y diagnóstico

| Comando        | Función                                                         |
| -------------- | --------------------------------------------------------------- |
| `chkdsk`       | Comprueba el sistema de archivos y posibles errores del disco.  |
| `sfc /scannow` | Revisa y repara archivos protegidos de Windows.                 |
| `DISM`         | Repara la imagen de Windows; sus opciones dependen de la tarea. |
| `shutdown`     | Apaga o reinicia el equipo.                                     |

> **Precaución:** algunos comandos modifican archivos, servicios, procesos o configuración. Antes de ejecutarlos, comprueba los parámetros y asegúrate de tener permisos y copias de seguridad cuando corresponda.

## 2. Búsqueda de información y uso responsable de Internet

Internet facilita el acceso a información, software, vídeos y otros contenidos, pero es importante comprobar la fiabilidad de las fuentes y respetar los derechos de autor.

### Qué tener en cuenta

* Comprueba quién publica la información, su fecha y si coincide con otras fuentes fiables.
* Descarga programas desde la página oficial del desarrollador o repositorios confiables.
* Desconfía de webs que piden instalar extensiones, ejecutables o desactivar la protección del sistema sin una razón clara.
* Respeta los derechos de autor y las licencias. No todo contenido que está disponible en Internet se puede copiar, distribuir o descargar libremente.
* Evita compartir datos personales o credenciales en páginas que no sean de confianza.

### Derechos de autor y páginas web

El acceso a una página web no implica que su contenido esté autorizado para su distribución. La propiedad intelectual protege obras y contenidos según la legislación aplicable. Es recomendable utilizar fuentes oficiales, servicios autorizados y materiales que indiquen claramente sus licencias o permisos.

El Ministerio de Cultura dispone de información relacionada con la lucha contra la piratería y recursos para identificar sitios web asociados a infracciones de propiedad intelectual. Consulta la fuente oficial para obtener información actualizada.

## 3. Recursos para seguir aprendiendo

Los siguientes recursos pueden servir para ampliar lo visto en clase y consultar ejemplos prácticos:

* **Listado de comandos Windows 10 y 11:** recopilación de comandos y referencias para practicar desde la consola.
* **Playlist de YouTube:** material audiovisual para seguir aprendiendo y repasar conceptos.

{% hint style="info" %}
Los enlaces son recursos de consulta complementarios. Conviene practicar los comandos en un entorno de prueba y verificar la información antes de aplicarla en un equipo real.
{% endhint %}

### Enlaces de referencia

* [Listado de comandos en Windows 10 y 11 — elhacker.NET](https://blog.elhacker.net/2024/11/listado-de-comandos-en-windows-10-11.html)
* [Ministerio de Cultura — listado de webs en el contexto de lucha contra la piratería](https://www.cultura.gob.es/cultura/propiedadintelectual/lucha-contra-la-pirateria/s2cpi/listadowebs.html)
* [Playlist de YouTube facilitada para RA1](https://youtube.com/playlist?list=PL46-B5QR6sHleyaafOF3Vp1ZpiUEtHJ40)

## 4. Práctica recomendada

Para familiarizarte con CMD, puedes practicar estas tareas en un equipo de pruebas:

1. Consultar el nombre del equipo con `hostname`.
2. Mostrar el contenido de una carpeta con `dir`.
3. Crear una carpeta de práctica con `mkdir`.
4. Crear un archivo de texto con `echo`.
5. Ver su contenido con `type`.
6. Copiarlo y cambiarle el nombre.
7. Consultar la configuración de red con `ipconfig`.
8. Comprobar la resolución de un dominio con `nslookup`.

Al terminar, elimina únicamente los archivos y carpetas de prueba que hayas creado.
