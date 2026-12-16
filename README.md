# ¿Qué hace popular a una canción en Spotify?

Análisis de **28.350 canciones** de Spotify para entender qué diferencia a las canciones de alta popularidad del resto: su **duración**, si son **remixes** y **cuándo se lanzan**.

**Herramientas:** Python (pandas, NumPy, Matplotlib, seaborn, SciPy) · Google Colab · Power BI (Power Query y DAX)

📓 [Notebook con todo el análisis](PFI_Spotify.ipynb) · 📊 [Tablero de Power BI](powerbi/PFI_Spotify.pbix) · 🎤 [Presentación](docs/presentacion.pdf)

---

## Resumen

- Solo **1 de cada 5 canciones (21,1%)** alcanza popularidad alta.
- **Cuanto más larga la canción, menos popular:** entre las de más de 5 minutos, el 47% tiene popularidad baja, contra el 27% de las de menos de 3.
- **El viernes es el día de estreno:** concentra el 50,7% de los lanzamientos. Pasó del 18% (hasta 2014) al 67% (2016-2020) después del *Global Release Day* de 2015.
- **Las canciones se acortan:** la duración mediana bajó de 4,61 min en 1990 a 3,15 min en 2020.
- **Los remixes explican solo el 16%** de la menor popularidad de las canciones largas. La duración tiene un efecto propio.

## La pregunta

| # | Tipo de análisis | Pregunta |
|---|---|---|
| 1 | Descriptivo | ¿Cómo se distribuye la popularidad y cuánto dura la canción típica de cada nivel? |
| 2 | Exploratorio | ¿Qué días y meses concentran los lanzamientos? ¿Hay estacionalidad? |
| 3 | Diagnóstico | ¿Las canciones largas son menos populares porque muchas son remixes? |

## Los datos

[Spotify Songs – TidyTuesday (enero 2020)](https://github.com/rfordatascience/tidytuesday/tree/main/data/2020/2020-01-21), obtenido de la API de Spotify. Son 32.833 filas y 23 columnas: popularidad (0 a 100), duración, fecha de lanzamiento, género de la playlist y métricas de audio.

### Limpieza: decisiones clave

| Problema | Decisión |
|---|---|
| La misma canción aparece en varias playlists (4.477 repetidas) | Una fila por `track_id`, para no contar dos veces una canción en los promedios |
| 5 filas sin nombre, artista ni álbum | Eliminadas: sin nombre no se puede saber si es remix |
| 2 pistas de menos de 30 segundos (una es un saludo grabado) | Eliminadas |
| Outliers de duración (4,2% por IQR) | Conservados: son canciones reales y son justo lo que estudia el objetivo 3 |
| Fechas en 3 formatos (día, mes o solo año) | Se guardó la precisión de cada fecha antes de convertirla |
| 2.814 canciones con fecha "1 de enero" (contra 30 el 2 de enero) | Son fechas de relleno: se excluyen del análisis por día y mes. Sin esto, enero aparecía como el mes con más lanzamientos |

El dataset limpio (28.350 filas, 21 columnas) se valida con `assert`: tipos, unicidad, rangos y consistencia de las variables nuevas.

## Hallazgos

### 1. Las canciones largas son menos populares

![Nivel de popularidad por rango de duración](img/popularidad_por_duracion.png)

La popularidad media baja de 42 puntos (menos de 3 min) a 31 (más de 5 min). Las canciones de 3 a 4 minutos son las que más llegan a popularidad alta (24%).

### 2. El viernes se volvió el día de lanzamiento

![Porcentaje de canciones lanzadas un viernes por año](img/viernes_por_anio.png)

Hasta 2014 el día preferido era el martes (39%). Desde el *Global Release Day* (julio de 2015), dos de cada tres canciones salen un viernes. Los datos reflejan un cambio real de la industria.

### 3. Octubre y noviembre son temporada alta

![Lanzamientos por mes](img/lanzamientos_por_mes.png)

Octubre (10,9%) y noviembre (12,0%) superan el reparto parejo de 8,3% por mes. Febrero es el mínimo (5,8%).

### 4. La música se acorta año a año

![Duración mediana por año](img/duracion_por_anio.png)

### 5. Diagnóstico: ¿es culpa de los remixes? Solo en parte

![Popularidad por duración, originales vs. remixes](img/originales_vs_remixes.png)

| Prueba (ANOVA de un factor) | F | p-valor | eta² |
|---|---|---|---|
| Popularidad según remix / original | 253,3 | 8,6 × 10⁻⁵⁷ | 0,009 |
| Popularidad según rango de duración | 193,1 | 6,0 × 10⁻¹²⁴ | 0,020 |
| Ídem, solo canciones originales | 120,9 | 9,9 × 10⁻⁷⁸ | 0,014 |

Los remixes son menos populares (32 contra 40) y abundan entre las canciones largas (17,9% contra 5,8%). Pero aun sin remixes, las originales de más de 5 minutos tienen 8 puntos menos. Los remixes explican apenas el 16% de la diferencia.

**Ojo con el tamaño del efecto:** con casi 30 mil canciones, cualquier diferencia da p < 0,05. El eta² muestra que la duración explica cerca del 2% de la variación de la popularidad. Es un efecto real pero chico: la popularidad depende sobre todo de factores que no están en el dataset, como la fama del artista o la promoción.

## Recomendaciones

- Priorizar versiones de **3 a 4 minutos** para el lanzamiento principal.
- Publicar remixes y versiones extendidas **como complemento**, no como lanzamiento principal.
- Lanzar **los viernes** y planificar campañas para **octubre y noviembre**.
- Para seguir: sumar reproducciones, saltos y seguidores del artista, que explican más que las métricas de audio.

## Tablero de Power BI

Una página por objetivo, con filtros por género, remix y año. Medidas DAX: canciones, popularidad media, duración mediana, % popularidad alta, % viernes y % remix.

![Tablero descriptivo](img/powerbi_1_descriptivo.png)
![Tablero exploratorio](img/powerbi_2_exploratorio.png)
![Tablero diagnóstico](img/powerbi_3_diagnostico.png)

## Limitaciones

- La muestra sale de playlists de 6 géneros, no del catálogo completo.
- La popularidad es una foto de comienzos de 2020.
- Los remixes se detectan por el nombre (remix, mix, extended), así que puede haber errores de clasificación.
- Son asociaciones, no relaciones de causa y efecto.

## Cómo ejecutarlo

```bash
pip install -r requirements.txt
jupyter notebook PFI_Spotify.ipynb
```

El notebook descarga el dataset desde TidyTuesday, así que no necesita archivos locales. También se puede abrir en Google Colab. Genera `datos/limpios/spotify_limpio.csv` (separador `;` y coma decimal, para Power BI en español), que es el archivo que usa el tablero.

## Estructura

```
├── PFI_Spotify.ipynb        Análisis completo: limpieza, validación, descriptivo, exploratorio y diagnóstico
├── datos/limpios/           Dataset limpio para Power BI
├── powerbi/                 Tablero (.pbix)
├── docs/                    Presentación en PDF
└── img/                     Gráficos y capturas del tablero
```

## Autor

**Gabriel Gudiño**. Proyecto Final Integrador de *Introducción al Análisis de Datos*, Tecnicatura Universitaria en Programación, UTN Facultad Regional San Francisco (diciembre 2026).

📫 [LinkedIn](https://www.linkedin.com/in/gabriel-gudi%C3%B1o-539319254/)

