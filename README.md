# Análisis ConnectaTel

Análisis del comportamiento de los clientes de ConnectaTel, una empresa de telecomunicaciones con operaciones en México y Colombia. Proyecto del Sprint 7 del programa de Data Analytics de TripleTen.

## Objetivo

Entender cómo usan los clientes los servicios de llamadas y mensajes, detectar comportamientos atípicos y crear segmentos que ayuden a mejorar la oferta de planes.

## Datasets

| Archivo | Contenido | Tamaño |
|---|---|---|
| `plans.csv` | Planes Básico y Premium: precio, minutos, mensajes y GB incluidos, y costo por extra | 2 filas, 8 columnas |
| `users_latam.csv` | Clientes: edad, ciudad, fecha de registro, plan y fecha de baja | 4,000 filas, 8 columnas |
| `usage.csv` | Uso durante 2024: llamadas (duración) y mensajes (longitud) | 40,000 filas, 6 columnas |

Los datasets los proporciona TripleTen y no se incluyen en este repositorio.

## Etapas del análisis

1. **Carga y exploración** de los tres datasets.
2. **Calidad de datos**: nulos, sentinels (`-999` en `age`, `?` en `city`) y fechas fuera de rango (año 2026).
3. **Limpieza**: edad imputada con la mediana; ciudades desconocidas y fechas imposibles marcadas como nulas.
4. **Resumen estadístico** por usuario: mensajes, llamadas y minutos.
5. **Visualización y outliers** con histogramas, boxplots y el método IQR.
6. **Segmentación** por nivel de uso (bajo, medio, alto) y por edad (joven, adulto, adulto mayor).
7. **Análisis ejecutivo** con conclusiones y recomendaciones.

## Resultados principales

- El 73.6% de los clientes es de uso medio, el 19.5% de bajo uso y el 7% de alto uso.
- La edad casi no cambia el uso: los tres grupos promedian entre 23 y 24 minutos de llamada.
- Los clientes Premium consumen casi lo mismo que los de Básico (24.1 y 22.9 minutos en promedio), aunque pagan 25 USD al mes frente a 12 USD.
- Los outliers (entre 0.75% y 2.73% de los usuarios, según la variable) se mantuvieron porque son valores plausibles de clientes intensivos.

## Cómo ejecutar el notebook

**En Google Colab**

1. Abre [Google Colab](https://colab.research.google.com) y sube el archivo `.ipynb`, o ábrelo desde la pestaña GitHub.
2. Sube los tres CSV a la sesión.
3. Cambia las rutas de la celda de carga: de `/datasets/plans.csv` a `plans.csv`, y lo mismo con los otros dos.
4. Ejecuta todas las celdas en orden.

**En local**

```bash
pip install pandas seaborn matplotlib jupyter
jupyter notebook
```

Después, coloca los CSV junto al notebook y cambia las rutas igual que en Colab.

## Guía de reproducción

Las celdas deben ejecutarse en orden, porque cada paso usa el resultado del anterior. Para comprobar que todo salió bien:

- Tras la limpieza, `city` tiene 565 nulos y `reg_date` tiene 40.
- `user_profile` tiene 4,000 usuarios con datos de uso completos.
- Los outliers son 46 en mensajes, 30 en llamadas y 109 en minutos.

## Herramientas

Python, pandas, seaborn, matplotlib y Jupyter Notebook.
