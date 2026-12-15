# MedNER

Repositorio del proyecto MedNER.

## Orden de ejecución

Ejecutar los notebooks en este orden:

1. `notebooks/00_datos.ipynb` — descarga, conversión a BIO y estadísticas.
2. `notebooks/01_z1_encoders.ipynb` — dos modelos y tres learning rates; evaluación en test.
3. `notebooks/02_z2_granularidad.ipynb` — G1, G2, G3 y análisis.
4. `notebooks/03_z3_llm.ipynb` — zero-shot, few-shot y LLM-to-BIO.
5. `notebooks/04_extras.ipynb` — exploraciones opcionales.

## Estructura

- `notebooks/`: notebooks del proyecto.
- `resultados/`: resultados CSV, salidas crudas del LLM y errores analizados.
- `figuras/`: curva few-shot, long tail y matriz de confusión.
- `informe/`: informe final (LaTeX o Word).
- `declaracion_IA.md`: herramientas de IA utilizadas y finalidad.

## Reproducibilidad

Registrar aquí las versiones de librerías, semillas y configuración de ejecución.
Los notebooks deben ejecutarse de principio a fin en el entorno GPU T4 indicado para el proyecto.
