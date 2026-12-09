# Fórmula 1 (2016–2025): del dato a la evidencia visual

**Proyecto Integrador · Visualización de Grandes Volúmenes de Datos · 2026**
Integrantes: Emilio Cerrate · Benjamin Tame · Joaquin Perea

Análisis visual e interactivo de diez temporadas de Fórmula 1 (2016–2025) a partir de los datos públicos de carreras, vueltas, paradas en boxes, circuitos y escuderías. El proyecto formula cuatro preguntas, elige para cada una la representación según los datos y la tarea, y documenta las decisiones de visualización y la interpretación de la evidencia.

## Fuente de los datos

[Formula 1 Race Data](https://www.kaggle.com/datasets/jtrotman/formula-1-race-data), publicado en Kaggle por J. Trotman. Se usa solo este dataset, sin fuentes externas.

Los archivos CSV originales están en la carpeta `data/` (por ejemplo `races.csv`, `results.csv`, `lap_times.csv`, `pit_stops.csv`, `circuits.csv`). Si no estuvieran, se pueden descargar del enlace anterior y copiar en `data/`, con los mismos nombres. El análisis se limita a las **temporadas 2016 a 2025** (2026 se excluye por estar incompleta).

## Estructura del repositorio

```
.
├── data/                      # CSV originales (Kaggle)
│   └── processed/             # tablas limpias; las genera la Parte 1 del notebook (no se versionan)
├── notebooks/
│   └── Proyecto_Integrador_F1.ipynb   # notebook único: Partes 1 a 5
├── requirements.txt
└── README.md
```

## Preguntas, enfoques y técnicas

El notebook `Proyecto_Integrador_F1.ipynb` está dividido en cinco partes, en el orden en que debe ejecutarse. La Parte 1 prepara los datos y las Partes 2 a 5 responden una pregunta cada una.

| Parte | Pregunta | Enfoque | Técnicas principales | Interacción |
|---|---|---|---|---|
| Parte 2 | **P1.** ¿Cuánto pesa la posición de largada en el resultado y cambia según el circuito? | Multidimensional | Mapa de calor largada × llegada, caja con puntos por circuito, dispersión por circuito con correlación de Spearman y prueba de permutaciones | Selector de circuito sobre un fondo de contexto |
| Parte 3 | **P2.** ¿Cómo se desarrolla una carrera vuelta a vuelta y qué impacto tienen las paradas? | Temporal y multidimensional | *Slope chart* y *bump chart* coordinados, *small multiples* alineados por la parada, mapa de calor temporal | Selector de carrera, de temporada y de tipo de parada |
| Parte 4 | **P3.** ¿Dónde se corre y qué circuitos favorecen o penalizan la altitud, las paradas y los abandonos? | Geoespacial y multidimensional | Mapa de símbolos proporcionales, dispersiones con correlación, barras ordenadas con intervalos de confianza | Selector de variable en el mapa y de medida en las barras |
| Parte 5 | **P4.** ¿Cómo evolucionó el dominio de las escuderías entre 2016 y 2025? | Temporal | *Bump chart* de la jerarquía anual, mapa de calor temporal | Selector de resalte de escuderías |

El proyecto combina los enfoques **temporal**, **geoespacial** y **multidimensional**, y cada parte sigue la estructura de la guía del informe: *Pregunta y tarea → Preparación específica → Decisiones de visualización → Visualización y evidencia → Interpretación*, además de las limitaciones y de una tabla que describe la interacción (sección 5 del informe).

## Cómo reproducir el análisis

1. **Requisitos:** Python 3.11 o superior.
2. **Instalar las dependencias** (idealmente en un entorno virtual):
   ```bash
   pip install -r requirements.txt
   ```
3. **Abrir Jupyter** desde la raíz del repositorio:
   ```bash
   jupyter notebook
   ```
4. **Abrir** `notebooks/Proyecto_Integrador_F1.ipynb` y ejecutarlo completo, en orden (*Kernel → Restart & Run All*). La **Parte 1** lee los CSV de `data/` y genera las seis tablas de `data/processed/` que usan las Partes 2 a 5 (`dim_carrera`, `resultados`, `vueltas`, `paradas`, `circuitos_resumen`, `equipo_temporada`), por lo que el orden importa. Los resultados son reproducibles: los remuestreos y las permutaciones usan semilla fija.

> **Rutas.** El notebook usa rutas relativas (`../data`), por lo que hay que abrirlo desde la carpeta `notebooks/` del repositorio, tal como lo abre Jupyter al lanzarse desde la raíz.

> **Mapa de la P3.** El mapa de la Parte 4 descarga el contorno de países desde `cdn.plot.ly`, por lo que **necesita conexión a internet** al visualizarse. El resto de las figuras funcionan sin conexión.

### Dependencias

| Paquete | Uso |
|---|---|
| `numpy`, `pandas` | carga, limpieza y transformación |
| `plotly` | todas las visualizaciones e interacciones |
| `scipy` | correlaciones, chi-cuadrado y prueba binomial (Parte 4) |
| `notebook` | ejecución del notebook |

## Decisiones de preparación (resumen)

El detalle está en la Parte 1 del notebook (secciones 2 y 3 del informe).

- **Recorte temporal:** 214 carreras de 2016 a 2025; el filtro se aplica una vez sobre `races` y el resto de las tablas lo hereda por `raceId`.
- **Posición de largada válida:** se excluyen los pilotos que largaron desde boxes, los que no largaron y las carreras sin parrilla en el origen (213 de las 214 carreras son utilizables para la largada).
- **Paradas:** se clasifican en *normales*, *largas* y *extremas* (más de 120 s, asociadas a banderas rojas o reparaciones mayores); los análisis de duración usan solo las normales.
- **Linaje de escuderías:** los equipos que cambian de nombre se agrupan (por ejemplo, Toro Rosso → AlphaTauri → RB) para seguir su trayectoria.
- **Muestra mínima por circuito:** los circuitos con menos de 5 carreras se muestran en el mapa pero no se comparan.

## Resultados principales

- **P1:** la posición de largada se asocia fuertemente con la de llegada (correlación de Spearman media de 0,62 por carrera). Quien largó primero gana el 53,5 % de las carreras y llega al podio el 80,8 %; el 87,3 % de los ganadores salió de los tres primeros puestos de la parrilla. Las diferencias entre circuitos no se distinguen del azar (p = 0,27 en la prueba de permutaciones).
- **P2:** entrar a boxes cuesta entre 2,6 y 4,9 posiciones en la vuelta siguiente, según el puesto de entrada, y solo se recupera un tercio a dos quintos en seis vueltas. Las paradas tardías pasan de 1,4–3,2 % hasta 2018 a 10,8 % en 2021 y 12,2 % en 2025.
- **P3:** la altitud no se asocia con los abandonos, las fallas, los accidentes ni con las paradas (|ρ| ≤ 0,10), aunque solo México está a gran altura. Albert Park es el circuito que más se separa del promedio en abandonos (25,5 % contra 15,5 %).
- **P4:** el dominio es cíclico. Mercedes lideró en puntos de carrera de 2016 a 2021 (entre 27,6 % y 36,1 % de los puntos), Red Bull en 2022 (32,3 %) y 2023 (35,2 %) y McLaren en 2024 (24,9 %) y 2025 (32,0 %). McLaren pasó del 6.º puesto en 2016 al 1.º en 2024 y 2025. El ranking usa solo puntos de carrera (sin *sprints*), por lo que difiere del oficial en 2018, 2020 y 2022.

## Limitaciones generales

- Las comparaciones entre circuitos, equipos y temporadas describen **asociaciones**, no causas: un circuito o un equipo reúne muchos factores a la vez.
- El dataset no incluye clima, neumáticos ni neutralizaciones (*safety car*, banderas), que influyen en las paradas y los cambios de posición.
- Con 22 circuitos de muestra suficiente, las correlaciones entre circuitos detectan solo asociaciones fuertes.
