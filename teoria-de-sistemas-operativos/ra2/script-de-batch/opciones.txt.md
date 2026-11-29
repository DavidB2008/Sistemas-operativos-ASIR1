# Opciones.txt

```
echo off
chcp 65001
set log=backup_log.txt
:inicio
rem Menú de usuario
echo 1. Comprobación de archivos
echo 2. Comprobación de red
set /p opcion=¿Que opción eliges?
if %opcion%==1 (goto opcion1) else (goto opcion2)
:opcion1
rem Comprobación de archivo
set /p archivo=¿Qué archivo quieres buscar?
echo Iniciando comprobación de respaldo...>> %log%
if not exist %archivo% (
echo ERROR: Respaldo no encontrado.
echo [%date% %time%] ERROR: Respaldo no encontrado. >> %log%
pause
goto inicio
) else (
echo El respaldo existe.
echo [%date% %time%] El respaldo existe. >> %log%
pause
goto final
)
:opcion2
rem Comprobación de red
set /p servidor=¿Qué IP quieres comprobar?
ping /n 1 %servidor%>nul
echo El último código de error fue %errorlevel%
if %errorlevel%==0 (
echo Conexión correcta con el servidor %servidor%
echo Conexión correcta con el servidor %servidor% >>%log%
) else (
echo No hay conexión con el servidor %servidor%
echo No hay conexión con el servidor %servidor% >>%log%
)
:final
echo Comprobación finalizada, revisa el archivo de log: %log%
pause
goto inicio
```
