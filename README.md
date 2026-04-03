# Entorno

1. Crear el entorno
Comando: python -m venv .venv

¿Para qué sirve? Crea una "caja aislada" (la carpeta .venv) para que las librerías de este proyecto no se mezclen con otros ni dañen tu Python global.

2. Activar el entorno (Manual)
Comando (Windows): .\.venv\Scripts\Activate.ps1

¿Para qué sirve? Le dice a la terminal: "A partir de ahora, usa el Python que está dentro de la carpeta .venv". Sabrás que funciona porque aparece (.venv) al inicio de la línea.

3. Seleccionar Intérprete (En VS Code)
Acción: Ctrl + Shift + P > Python: Select Interpreter > Elegir .venv.

¿Para qué sirve? Para que VS Code entienda qué librerías estás usando, no te marque errores falsos en el código y active el entorno automáticamente cada vez que abras una terminal.
