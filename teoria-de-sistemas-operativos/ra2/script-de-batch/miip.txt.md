# Miip.txt

```
@echo off
ipconfig | find "IPv4." > ip.tmp
rem Cargamos la ip del fichero temporal y extraemos la parte que nos interesa
set /p miip=<ip.tmp
set miip=%miip:~47%
echo %miip%
rem Borramos el fichero temporal
del ip.tmp
```

