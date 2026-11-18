# Segmentación de consumidores de pinole azul con K-Prototypes

La libreta [Pipeline_Pinole_KPrototypes.ipynb](Pipeline_Pinole_KPrototypes.ipynb) analiza una encuesta sobre hábitos de consumo y percepción de alimentos saludables. El objetivo es identificar perfiles de participantes según su interés por la alimentación saludable, su familiaridad con el pinole y su valoración de los atributos del producto. El análisis se enmarca en la valorización del maíz azul y de productos regionales como el pinole Tenkui en la Sierra Nevada de Puebla.

## Datos de origen

| Campo | Descripción |
| --- | --- |
| Encuesta | *Septiembre Final Encuesta de hábitos de consumo y percepción de alimentos saludables procedentes de la Sierra Nevada de Puebla. (respuestas)* |
| Autoría | Melissa Villalobos Espinosa, Julieta del Carmen Villalobos Espinosa, Luis Omar Colombo Mendoza, Angel Isaac Albor Barona, Mayra Nicolas García y María Elisa Espinosa Valdes |
| Recolección | Septiembre de 2025 a febrero de 2026. Encuesta en línea distribuida principalmente entre participantes del centro de México. |
| Archivo de entrada | `pinole.csv`, con 454 respuestas y 44 columnas de origen |
| Uso de los datos | Investigación académica y análisis del comportamiento del consumidor. Según la ficha original, las respuestas se recopilaron de forma anónima. |

## Preparación de los datos

1. **Renombrar y seleccionar columnas.** Los encabezados se renombran por posición. Se excluyen `marca_temporal`, `fecha`, `ciudad/localidad`, `medios_de_informacion_de_noticias_o_intereses`, `correo_u_opinion` y `marcas_que_conoce`. Se conservan las preguntas sobre marcas de pinole conocidas y la importancia de la reputación de la marca. La matriz de entrenamiento contiene **454 filas y 38 variables** antes de incorporar la etiqueta `Cluster`.
2. **Homologar categorías y tratar faltantes.** En género, «Prefiero no decirlo» y «No binario» se agrupan en `otro`. Las demás respuestas se homologan a `femenino` y `masculino`. Las frecuencias y ocasiones de consumo faltantes reciben inicialmente «Sin respuesta». La intención de compra faltante recibe la categoría neutral. La falta de información sobre experiencia con pinole azul se incorpora a la categoría de desconocimiento y ausencia de consumo.
3. **Convertir las escalas de interés e importancia.** Se extrae el primer dígito de cada respuesta en 21 variables ordinales. Las respuestas válidas se conservan en la escala de 1 a 5 y las que carecen de un dígito se codifican como 0. Edad, ingreso familiar e intención de compra permanecen como categorías de texto.
4. **Agrupar respuestas abiertas y múltiples.** Ocho preguntas se normalizan con reglas de texto. Incluyen hábitos alimenticios, alimentos consumidos en el desayuno o refrigerio, asociaciones con el pinole, ocasiones y formas de consumo, sabores, beneficios percibidos y lugares de compra. Las reglas devuelven etiquetas categóricas que pueden combinar varios temas.
5. **Preparar la matriz mixta.** Se estandarizan las variables numéricas con `StandardScaler` en una copia de los datos. Las columnas categóricas se entregan a K-Prototypes mediante sus índices. La tabla utilizada para describir los perfiles conserva las puntuaciones previas a la estandarización.

## Entrenamiento y evaluación

Se explora el costo de K-Prototypes para valores de `k` entre 1 y 10 con el método del codo. Una segunda exploración reporta estos costos para `k` de 2 a 5. Esa exploración usa `random_state=0`.

| Número de clústeres | Costo registrado |
| ---: | ---: |
| 2 | 7926.33 |
| 3 | 6590.00 |
| 4 | 5892.07 |
| 5 | 5521.81 |

Se eligió **`k=3`** de forma exploratoria. El descenso del costo fue mayor de 2 a 3 que en los incrementos siguientes. El ajuste final usa `init='Cao'`, `random_state=42` y `n_jobs=-1`. Su **coeficiente de silueta es 0.2776**, calculado con la matriz de distancias de Gower y las etiquetas finales. El valor indica una separación limitada entre los perfiles y se usa para interpretar la segmentación como un resultado descriptivo de la muestra.

## Resultados

| ID del modelo | Clúster | Color | Participantes | Proporción | Perfil observado |
| ---: | --- | --- | ---: | ---: | --- |
| 0 | Primero | Morado `#7B2CBF` | 186 | 40.97 % | Mayor interés en nutrición y productos naturales y mayor valoración de los atributos del pinole. El 100 % declara conocer el pinole. |
| 1 | Segundo | Azul `#2E86AB` | 134 | 29.52 % | Baja familiaridad con el pinole. El 96.3 % declara desconocerlo y también se observa un 96.3 % de ceros en las variables de valoración del pinole examinadas en el radar. |
| 2 | Tercero | Amarillo `#F2C94C` | 134 | 29.52 % | El 93.3 % declara conocer el pinole. Presenta menor interés en alimentación saludable y valoraciones más bajas del producto que el Primero. |

Los porcentajes pueden sumar 100.01 % por redondeo. Las medias cercanas a cero del Segundo reflejan la codificación de faltantes y deben leerse como un indicador de baja cobertura de respuestas en esas preguntas. Algunas categorías de desconocimiento y neutralidad incluyen imputaciones, lo que también influye en la separación observada.

## Figuras y salidas

| Archivo | Contenido |
| --- | --- |
| `metodo_del_codo.png` | Costo de K-Prototypes para `k` de 1 a 10. |
| `visualizacion_clusters_finales.png` | Proyección PCA de dos componentes, coloreada con las etiquetas finales. Las variables dummy se generan para esta proyección. |
| `distribucion_participantes_por_cluster.png` | Conteo y porcentaje de participantes por clúster. |
| `radar.png` | Medias por clúster de siete variables individuales. Incluye interés en nutrición, actividad física y productos orgánicos/naturales, además de valoración del producto 100 % natural, beneficios para la salud, origen local y sabor y textura. |

Las cuatro figuras se exportan como PNG a 300 dpi. El perfil tabular `df_analisis` resume conteos, modas de variables categóricas y medias de variables ordinales. La etiqueta de cada participante queda en `df['Cluster']`. La libreta incluye una línea comentada para exportar `dataset_pinole_limpio.csv` antes de incorporar las etiquetas.

## Reproducción

Nota antes de instalar dependencias: La versión de Python utilizada en esta libreta es 3.6.15
Si no quieres desisntalar tu versión actual de python, pyede usar 'pyenv', para administrar diferentes versiones de Python.

1. Instala las dependencias en el entorno que usarás como kernel de Jupyter.

   ```bash
   python -m pip install jupyter pandas numpy matplotlib seaborn scikit-learn kmodes gower
   ```

2. Abre la libreta y ajusta la ruta de `pinole.csv`. Mantén el orden original de las 44 columnas porque el renombrado depende de su posición.
3. Ajusta las rutas de exportación de las figuras. Crea la carpeta de salida antes de ejecutar el método del codo o comenta los guardados si solo quieres mostrar las figuras.
4. Para el radar, ajusta la ruta a `df_clusters_resultantes.csv`. La celda lee este archivo por separado y requiere la columna `Cluster` y las siete variables del radar. Para calcularlo con los grupos de la misma ejecución, sustituye la lectura del CSV por `df_cluster_resultantes = df.copy()` después de asignar los nombres a los clústeres y antes de la celda del radar.
5. Ejecuta las celdas en orden. Para inspeccionar los prototipos de la solución de tres grupos, usa `kproto_final.cluster_centroids_`. La celda de centroides de la libreta usa `kproto`, que al terminar la exploración corresponde al ajuste de cinco grupos.

Las cifras de este README proceden de las salidas y del análisis descriptivo guardados en la libreta. La documentación se verificó contra esas salidas sin reentrenar el modelo con los CSV de origen.
