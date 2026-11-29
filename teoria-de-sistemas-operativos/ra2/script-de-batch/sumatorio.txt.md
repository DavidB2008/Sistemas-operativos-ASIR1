# Sumatorio.txt

```
@echo off
chcp 65001
rem Script de preguntas de sumas
:inicio
set /p num1=Dime un número
set /p num2=Dimo otro número
set /a result=num1+num2
set /p comprobante=¿Cuánto es la suma de %num1% más %num2%?
if %comprobante%==%result% (goto correcto) else (goto incorrecto)
:incorrecto
echo Mal, te has equivocado!! Como en tu vida!
echo Vuelve a intentarlo...
pause
goto inicio
:correcto
echo Muy bien, estás triumfando en la vida!
echo Pulsa una tecla para terminar...
pause>nul
rem exit
```
