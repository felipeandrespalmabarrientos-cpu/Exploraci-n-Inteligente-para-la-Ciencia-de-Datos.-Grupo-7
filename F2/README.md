# MCDI503 — Evaluación Sumativa 2 | Fases 2 y 3

## EDA reproducible: supervivencia en el Titanic

**Universidad Andrés Bello · Magíster en Ciencia de Datos e Inteligencia Artificial**  
**Asignatura:** Exploración Inteligente para la Ciencia de Datos  
**Grupo 7:** Jorge Gutiérrez Jaramillo, Felipe Palma Barrientos y Cristian Grandón Grandón  
**Docente:** Sergio Paraíso M. · Noviembre de 2026

## Objetivo y alcance

Profundizar el diagnóstico de calidad y la exploración de los patrones de supervivencia iniciados en la Fase 1, mediante una preparación analítica trazable, análisis univariado y bivariado y evaluación de sensibilidad. El alcance es descriptivo: no se realizan pruebas de hipótesis, inferencias causales ni modelos predictivos.

## Archivos

```text
.
├── mcdi503_f23_sumativo_grupo7.ipynb
├── requirements.txt
├── README.md
└── mcdi503_f23_sumativo_grupo7.pdf  # informe complementario
```

El nombre del notebook corresponde a la convención de entrega; si el archivo descargado tiene el sufijo `(4)`, renombrarlo antes de entregar. El informe Word es la versión editable del PDF. No se requiere un directorio de datos ni un CSV externo.

## Configuración del entorno en VS Code (Windows)

1. Instalar Python y VS Code, con las extensiones Python y Jupyter de Microsoft. El entorno registrado en el notebook utiliza Python 3.14.8 en Windows.
2. Abrir la carpeta del proyecto en VS Code y una terminal PowerShell. Crear y activar el entorno virtual:

   ```powershell
   py -3.14 -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```

   Si PowerShell bloquea la activación, utilizar directamente `.\.venv\Scripts\python.exe` en lugar de `python` en los comandos siguientes, sin cambiar la política de seguridad.
3. Instalar las dependencias:

   ```powershell
   python -m pip install --upgrade pip
   python -m pip install -r requirements.txt
   python -m pip check
   ```

   Verificar que `requirements.txt` corresponda al entorno registrado. Las versiones informadas por el notebook son:

   ```text
   numpy==2.5.5
   pandas==2.3.3
   seaborn==0.13.2
   matplotlib==3.11.2
   ipykernel==7.4.0
   scipy==1.17.0
   ```

   Estas versiones se transcriben de las salidas almacenadas; su instalación exacta debe comprobarse en el entorno de entrega. Si alguna versión no está disponible, utilizar una combinación compatible, ejecutar nuevamente el notebook y documentar las versiones efectivas.
4. Abrir el notebook, seleccionar **Select Kernel → Python Environments → .venv**. Si no aparece, seleccionar el intérprete `.venv/Scripts/python.exe` mediante **Python: Select Interpreter**.
5. Ejecutar **Restart Kernel and Run All Cells**. Guardar el notebook con todas sus salidas. Verificar que no existan errores y que los controles de calidad e integridad se superen.

En Linux/macOS, crear el entorno con `python3.14 -m venv .venv` y activarlo con `source .venv/bin/activate`.

## Fuente y reproducibilidad

El dataset Titanic procede de [Seaborn Data](https://github.com/mwaskom/seaborn-data/blob/master/titanic.csv). La unidad de observación es el registro de pasajero. El CSV original (891 filas, 15 columnas) está comprimido con gzip y codificado en Base64 dentro del notebook; se recupera en memoria y se valida mediante SHA-256:

`81787d320d7f7b03df935e91de8bd19e11d45c5bbcab86ef4d4a76dc91b7d4f2`

La carga no requiere conexión a internet una vez instaladas las dependencias. `raw` conserva la fuente; `base` es la copia de trabajo y `df` la base analítica de 891 filas y 24 columnas. Los escenarios de sensibilidad no sustituyen la base principal.

## Flujo del notebook

| Sección | Contenido |
|---|---|
| 1–3 | Contexto, carga autónoma, versiones e inspección del dataset. |
| 4 | Faltantes, reglas de calidad, repeticiones y sensibilidad a imputación y deduplicación. |
| 5 | Normalización preventiva, integración interna por `pclass` y controles de integridad. |
| 6 | Variables derivadas, tramos etarios, etiquetas y trazabilidad. |
| 7 | Frecuencias, percentiles, IQR, MAD, asimetría, curtosis y gráficos. |
| 8 | Tasas por grupo, V de Cramér, comparaciones de distribuciones y correlaciones Pearson/Spearman. |
| 9 | Alertas IQR y MAD en edad y tarifa; sensibilidad de estadísticas descriptivas. |
| 10–11 | Síntesis CER, limitaciones, cierre y continuidad hacia Fase 4. |

## Principales resultados y decisiones

- 177 edades faltantes (19,87 %), 688 cubiertas faltantes (77,22 %) y 2 puertos desconocidos. Se conservan los faltantes y se documenta su distribución heterogénea.
- 107 repeticiones posteriores a la primera aparición; 160 filas pertenecen a grupos idénticos. Se conservan por falta de identificadores históricos. La deduplicación hipotética aumenta la supervivencia de 38,38 % a 41,20 %.
- Las 12 reglas de calidad no presentan incumplimientos antes ni después de la limpieza. La integración muchos-a-uno con una dimensión derivada de clase conserva los 891 registros.
- La supervivencia general es 38,38 % (342 registros). Sexo, clase y tamaño familiar presentan asociaciones descriptivas relevantes.
- IQR y MAD identifican 116 y 160 tarifas atípicas, respectivamente. La media tarifaria disminuye de 32,20 a 17,82 al excluir hipotéticamente las alertas IQR. Se conservan los extremos y las 15 tarifas cero al no existir evidencia de error.

## Limitaciones y continuidad

No se presume representatividad histórica, independencia de las observaciones ni causalidad. La integración utiliza una tabla derivada, no una fuente externa. En Fase 4 se evaluarán transformaciones, escalamiento, ingeniería y selección de características, incluyendo redundancias y el riesgo de fuga de información de `alive`.

## Referencias

- Paraíso, S. (2026). *Relaciones y análisis visual* [Apunte]. Universidad Andrés Bello.
- Tukey, J. W. (1977). *Exploratory data analysis*. Addison-Wesley.
- Waskom, M. (s. f.). *Titanic* [Conjunto de datos]. GitHub. https://github.com/mwaskom/seaborn-data/blob/master/titanic.csv
