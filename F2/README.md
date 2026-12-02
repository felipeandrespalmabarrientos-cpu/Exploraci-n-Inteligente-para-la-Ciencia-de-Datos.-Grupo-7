# MCDI503 — Fases 2 y 3 | Grupo 7

Análisis exploratorio Titanic. El notebook incluye el CSV original de Fase 1 comprimido y verifica su SHA-256. No requiere conexión para cargar datos.

## VS Code (Windows PowerShell)

```powershell
py -3.13 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m ipykernel install --user --name mcdi503-f23 --display-name "Python (MCDI503 F23)"
```

Instalar extensiones Python y Jupyter de VS Code. Abrir el notebook, seleccionar el kernel indicado y ejecutar **Run All**. Si PowerShell bloquea la activación, utilizar `.\.venv\Scripts\python.exe -m pip install -r requirements.txt` y seleccionar directamente ese intérprete. No es necesario cambiar la política de seguridad.

## Entrega

Los Word son editables; exportarlos a PDF con la plantilla institucional antes de subir a Canvas. La formativa es independiente; la sumativa se entrega junto al notebook ejecutado. No eliminar las salidas del notebook. La integración es interna, mediante dimensión de clase, no una segunda fuente independiente.
