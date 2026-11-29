# Condicional.txt

```
@echo off
:inicio
cls
set/p numero=Cuanto son 2+2?
if %numero%==4 (goto correcto) else (goto incorrecto)
:incorrecto
echo Mal!
echo Vuelve a intentarlo...
pause
goto inicio
rem
:correcto
echo Bien!
rem
echo Pulsa una tecla para salir
pause>nul
rem exit
```
