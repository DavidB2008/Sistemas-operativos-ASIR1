# Copy.txt

```
@echo off
rem Este script debe copiar archivos de una carpeta a otra
rem simulando una copia de seguridad
set/p source=De que archivo quieres hacer la copia?
set/p destination=A donde quieres enviarlo?
echo Creando copia de seguridad de %source% en %destination%
copy %source% %destination%
echo Copia de seguridad creada!
pause>nul
```

