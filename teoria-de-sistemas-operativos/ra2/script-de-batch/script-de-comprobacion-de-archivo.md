# Script de comprobación de archivo



```
@echo off
chcp 65001 >nul
set "log=log.txt"
:inicio
rem Menú de inicio
cls
echo ===========================
echo 1. Comprobación de archivos
echo 2. Lectura de log
echo 3. Salir
echo ===========================
set "opcion="
set /p opcion="¿Qué opción eliges? "
if "%opcion%"=="1" goto opcion1
if "%opcion%"=="2" goto opcion2
if "%opcion%"=="3" goto fin
rem Si no es ninguna de las opciones válidas, avisa y vuelve a empezar
echo.
echo Opción no válida. Por favor, introduce 1, 2 o 3.
pause
goto inicio
:opcion1
rem Comprobación de archivos
set /p archivo="¿Qué archivo quieres comprobar? "
echo Iniciando comprobación de archivo %archivo%... >> "%log%"
if not exist %archivo% (
echo ERROR: Archivo no encontrado.
echo [%date% %time%] ERROR: Archivo %archivo% no encontrado >> "%log%"
set /p nuevo="¿Quieres crear un nuevo archivo (si/no)? "
if /i "%nuevo%"=="no" goto inicio
type nul > "%archivo%.txt"
echo [%date% %time%] Nuevo archivo %archivo% creado. >> "%log%"
pause
goto inicio
) else (
echo Archivo encontrado.
echo [%date% %time%] %archivo% encontrado >> "%log%"
pause
goto inicio
)
:opcion2
type %log%
pause
goto inicio
:fin
echo Comprobaciones finalizadas, adiós!
pause
exit
```
