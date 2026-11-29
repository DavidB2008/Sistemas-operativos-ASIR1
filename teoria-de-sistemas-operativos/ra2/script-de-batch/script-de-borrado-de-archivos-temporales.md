# Script de borrado de archivos temporales

```
@echo off
set tempdirs="%temp%" "C:\Windows\Temp"
rem echo %tempdirs%
FOR %%f IN (%tempdirs%) DO (
if exist %%f (
echo Borrando %%f
del /s /q %%f\*
)
)
echo Limpieza completada
pause
```
