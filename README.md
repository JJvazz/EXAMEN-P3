# Sistema de Procesamiento y Ordenamiento Masivo de Datos

Aplicación de consola en Python desarrollada para el Examen Parcial 3 de la asignatura **Estructura de Datos** (Instituto Tecnológico de Mérida — Ingeniería en Ciberseguridad, 3ZA).

## Estructura del proyecto

- `main.py`: Menú interactivo de consola, medición de tiempos (`time.perf_counter()`) y orquestación general.
- `librerias/`: Paquete modular reutilizando las ADAs 1 a 4.
  - `__init__.py`: Exportación de funciones y clases del paquete.
  - `gestor_archivos.py`: Lectura y exportación de archivos `.txt` y `.xlsx` (`pandas` y `openpyxl` únicamente para E/S).
  - `ordenamiento_interno.py`: Burbuja, Inserción Directa, Selección, ShellSort, Quicksort (3 vías), Heapsort y RadixSort (con soporte para negativos).
  - `ordenamiento_externo.py`: Intercalación, Mezcla Directa y Mezcla Equilibrada con archivos temporales reales en disco.
  - `busquedas.py`: Secuencial, Binaria y `TablaHash` propia con encadenamiento por cubetas.
- `fragmentos_corregidos.py`: Los 7 fragmentos defectuosos del examen reparados y probados.
- `requirements.txt`: Dependencias permitidas (`pandas`, `openpyxl`).
- `exportados/`: Carpeta de salida para resultados ordenados en `.txt` y `.xlsx`.

## Requisitos e instalación

Requiere **Python 3.10 o superior**.

```bash
pip install -r requirements.txt
python main.py# Sistema de Procesamiento y Ordenamiento Masivo de Datos

Aplicación de consola en Python desarrollada para el Examen Parcial 3 de la asignatura **Estructura de Datos** (Instituto Tecnológico de Mérida — Ingeniería en Ciberseguridad, 3ZA).

## Estructura del proyecto

- `main.py`: Menú interactivo de consola, medición de tiempos (`time.perf_counter()`) y orquestación general.
- `librerias/`: Paquete modular reutilizando las ADAs 1 a 4.
  - `__init__.py`: Exportación de funciones y clases del paquete.
  - `gestor_archivos.py`: Lectura y exportación de archivos `.txt` y `.xlsx` (`pandas` y `openpyxl` únicamente para E/S).
  - `ordenamiento_interno.py`: Burbuja, Inserción Directa, Selección, ShellSort, Quicksort (3 vías), Heapsort y RadixSort (con soporte para negativos).
  - `ordenamiento_externo.py`: Intercalación, Mezcla Directa y Mezcla Equilibrada con archivos temporales reales en disco.
  - `busquedas.py`: Secuencial, Binaria y `TablaHash` propia con encadenamiento por cubetas.
- `fragmentos_corregidos.py`: Los 7 fragmentos defectuosos del examen reparados y probados.
- `requirements.txt`: Dependencias permitidas (`pandas`, `openpyxl`).
- `exportados/`: Carpeta de salida para resultados ordenados en `.txt` y `.xlsx`.

## Requisitos e instalación

Requiere **Python 3.10 o superior**.

```bash
pip install -r requirements.txt
python main.py
