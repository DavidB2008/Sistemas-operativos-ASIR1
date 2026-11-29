# Comprobante.txt

```
@echo off
chcp 65001
:inicio
rem comprobamos si existe un archivo
set /p archivo=¿Qué archivo quieres copiar?
set /p destino=¿A dónde quieres enviarlo?
if not exist %archivo% (
echo No se ha encontrado el archivo %archivo%
echo Vuelve a decirme el nombre del archivo
pause
goto inicio
)
if not exist %destino% (
echo La carpeta %destino% no existe, creándola...
mkdir %destino%
)
copy %archivo% %destino%
echo Archivo creado correctamente
pause>nul
```
