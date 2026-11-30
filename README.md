# Mini campaña de monitoreo acústico

Este proyecto documenta una mini campaña de monitoreo acústico realizada en parque Santa Inés, donde se grabó en tres puntos distintos para explorar si el paisaje sonoro varía según la ubicación. El objetivo es transformar esas grabaciones en un conjunto de datos organizado, trazable y analizable.


## 1. Pregunta

¿Varía el paisaje sonoro entre distintos puntos del parque?

## 2. Lugar

- **Lugar:** Parque Santa Inés, Valdivia
- **Por qué este lugar:** Se esperaba una alta diversidad sonora por la coexistencia de sonidos naturales y de tránsito vehicular, además de fácil acceso y espacio suficiente para ubicar puntos de monitoreo en distintos sectores.
- **Ambientes acústicos esperados:** Aves y sonidos de naturaleza en general, con mayor presencia de tráfico vehicular en el sector más cercano a la entrada del parque.
- **Fuentes sonoras esperadas:**
  - Biofonía: aves, otros sonidos de fauna.
  - Geofonía: viento y árboles.
  - Antropofonía: tráfico vehicular y personas caminando.


## 3. Diseño de muestreo

- Puntos: Tres puntos de grabación.
  - Punto A: Sector al norte de parroquia Santa Inés, a la derecha de calle Los Lingues y frente a boscosa área de esparcimiento. 
  - Punto B: Sector más al norte de los medidos del parque, a pocos metros de la entrada del mismo frente a Avenida los Robles.
  - Punto C: Sector más al sur de los tres puntos medidos del parque, frente a un humedal en un camino poco transitado, más alejado se encuentra un colegio.

- Duración por punto: Punto A: 50 minutos, Punto B y C: 40 minutos cada uno.
- Período: Lunes entre las 17:00 y 18:30 hrs.
- Total de audio: 5 audios × 20 minutos(aprox) + 1 audio x 30 minutos(aprox) = 135 minutos de audio aproximadamente.


## 4. Configuración de los equipos

| Punto | Modelo |
|---|---|
| A | Tascam DR-07x |
| B | Tascam DR-07 |
| C | Tascam DR-07 |

**Configuración:**

- **Formato de archivo:** WAV, 16 bits
- **Frecuencia de muestreo:** 44.1 kHz
- **Canales:** estéreo (configuración de micrófono XY)
- **Ganancia:** 75
- **Criterio de ganancia:** se buscó un nivel intermedio entre los lugares más silenciosos y los más ruidosos, de modo que una misma ganancia sirviera para los tres puntos.
- **Duración de grabación:** 5 grabaciones de 20 minutos y una de 30 minutos, 2 grabaciones por punto.
- **Fecha de grabación:** Lunes 7 de septiembre de 2026 entre las 17:00 y las 18:30 hrs.

## 5. Organización del proyecto
```text
soundscape_project/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── docs/
│
├── metadata/
│
├── notebooks/
│
├── figures/
│
├── outputs/
│
└── README.md
```

## 6. Etiquetado de los segmentos

Se etiquetaron manualmente todos los segmentos de 1 minuto obtenidos en la segmentación (5 por audio original, 30 en total, 10 por punto, revisar notebook sección 3). No se segmentó el audio completo: de cada grabación se usaron solo los primeros 5 minutos posteriores a los primeros 10 segundos, que se descartaron por posibles ruidos de inicio de grabación.

El etiquetado se repartió entre cuatro observadores segun el sector (unos se enfocaron en los entornos más naturales y otro en la zona de tráfico urbano), con doble revisión independiente en 6 segmentos y estandarización posterior de categorías para llegar a la tabla final. En los segmentos compartidos hubo coincidencia total en fuente dominante, calidad del audio y presencia general de aves, pero surgieron diferencias en el nivel de detalle y al separar viento de ruido de tráfico en zonas con flujo vehicular continuo. El análisis completo de concordancia y sesgos de escucha está en la sección *Acuerdo entre observadores* del *notebook*.

### Variables

| Variable | Valores |
|---|---|
| `segment_id` | Nombre del segmento, igual al del archivo |
| `point` | A, B o C |
| `dominant_source` | biophony / geophony / anthropophony / none |
| `biophony` | birds / insects / amphibians / mixed / none |
| `geophony` | wind / rain / water / none |
| `anthropophony` | traffic / airplane / voices / machinery / none |
| `quality` | good / wind / clipping / other |
| `comments` | Texto libre |

## 7. Reproducción del análisis

Para reproducir el análisis:

1. Configurar el entorno de Python utilizando `environment.yml`.
2. Descargar los archivos WAV y ubicarlos en `data/raw/`,
   separados por punto de monitoreo.
3. Verificar que los archivos de metadatos y etiquetas
   estén disponibles en `metadata/`.
4. Abrir `notebooks/analisis_paisaje.ipynb`.
5. Ejecutar las celdas en orden.

Los archivos originales se mantienen sin modificaciones en `data/raw/`. Los segmentos procesados se guardan en `data/processed/`, las figuras generadas en `figures/` y una síntesis del estudio en formato PDF en `docs/`.

## Declaración: Uso de inteligencia artificial

Se utilizó Claude (Anthropic) como apoyo en este proyecto para: escribir y corregir el código del notebook y mejorar la redacción. Las grabaciones, el etiquetado de los segmentos, las observaciones sobre los puntos y las conclusiones fueron realizados por el grupo.