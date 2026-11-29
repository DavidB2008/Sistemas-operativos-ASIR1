# Pruebared.txt

```
@echo off
chcp 65001
set /p servidor=¿Qué IP quieres comprobar?
ping /n 1 %servidor%>nul
echo El último código de error fue %errorlevel%
if %errorlevel%==0 (
echo Conexión correcta con el servidor %servidor%
) else (
echo No hay conexión con el servidor %servidor%
)
pause
```

