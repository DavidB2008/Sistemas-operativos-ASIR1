# Script de prompt

```
@echo off
rem **********************************************************
rem Un prompt incorporando el usuario, la ip de la máquina y un mensaje personalizado
rem Usar codificación OEM 850
rem **********************************************************
rem Aunque esta es la codificación por defecto de la consola de Windows
rem nos aseguramos de que use esta
chcp 850 > NUL
chcp 65001
rem Guardamos la IP
ipconfig | find "IPv4." > C:\ip.tmp
rem Cargamos la ip del fichero temporal y extraemos la parte que nos interesa
set /p miip=<ip.tmp
set miip=%miip:~47%
rem Borramos el fichero temporal
del ip.tmp
rem Generamos las líneas de código, copia el código donde pone el ASCII ART y recuerda
rem dejar el “$_” al final para indicar un salto de línea
set l1=$S ┌──[%username%@%computername%][%miip%]$_
set l2=$S │ aquí va el ASCII ART $_
set l3=$S │ aquí va el ASCII ART $_
set l4=$S │ aquí va el ASCII ART $_
set l5=$S │ aquí va el ASCII ART $_
set l6=$S │ aquí va el ASCII ART $_
set l7=$S │ aquí va el ASCII ART $_
set l8=$S └──$S[ $P ]$S$G$S
rem Incorporación de todos los elementos al prompt
prompt %l1%%l2%%l3%%l4%%l5%%l6%%l7%%l8%
rem Eliminación de variables usadas
rem El hecho de usar paréntesis al inicio y al fin es para asegurarse
rem de que no hay ningún espacio después del símbolo de igual
(set miip=)
(set l1=)
(set l2=)
(set l3=)
(set l4=)
(set l5=)
(set l6=)
(set l7=)
(set l8=)
```
