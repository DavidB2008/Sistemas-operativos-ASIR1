# Script de calculadora

```
@echo off
rem Script de calculadora con batch
:inicio
cls
set/p num1="Dime un numero: "
set/p num2="Dime otro número: "
echo Dime que operación quieres hacer
set/p op=" (+,-,*,/): "
if "%op%"=="+" (
set/a result=num1+num2
)
if "%op%"=="-" (
set/a result=num1-num2
)
if "%op%"=="*" (
set/a result=num1*num2
)
if "%op%"=="/" (
if %num2%==0 (
echo División por 0 no permitida
pause>nul
goto inicio )
set/a result=num1/num2
)
echo El resultado es %result%
pause>nul
```

