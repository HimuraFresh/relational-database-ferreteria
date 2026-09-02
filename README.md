# Madrid Traffic Warehouse

Almacén de datos y pipeline ELT sobre los datos abiertos de tráfico del
Ayuntamiento de Madrid.

> **Estado: en construcción.** El repositorio se está reescribiendo desde cero.
> El roadmap de abajo refleja qué está hecho y qué no.

## Objetivo

Construir un almacén de datos analítico a partir de fuentes públicas reales,
cubriendo el ciclo completo de ingeniería de datos: ingesta incremental,
modelado dimensional, transformación en SQL, control de calidad y orquestación.

La ciudad de Madrid publica las mediciones de sus más de 4.000 puntos de medida
de tráfico cada 15 minutos, con histórico desde julio de 2013. Eso supone del
orden de diez millones de registros mensuales, volumen suficiente para que las
decisiones de modelado, indexación y particionado tengan consecuencias medibles.

## Preguntas que el modelo debe poder responder

- ¿Cómo varía la intensidad de tráfico por hora, día de la semana y temporada?
- ¿Qué efecto tuvieron las zonas de bajas emisiones sobre el tráfico en las
  áreas afectadas frente al resto de la ciudad?
- ¿Qué relación hay entre intensidad de tráfico y calidad del aire?
- ¿Qué puntos de medida presentan lecturas anómalas o dejan de reportar, y desde
  cuándo?

## Fuentes de datos

| Fuente | Contenido | Frecuencia |
|---|---|---|
| [Tráfico. Histórico de datos desde 2013](https://datos.madrid.es/dataset/208627-0-transporte-ptomedida-historico) | Mediciones de intensidad, ocupación y carga por punto y cada 15 minutos | Mensual |
| Tráfico. Ubicación de los puntos de medida | Catálogo de puntos con coordenadas y tipo | Mensual |
| Calidad del aire | Mediciones horarias por estación y contaminante | Diaria / mensual |

Todas proceden del [Portal de Datos Abiertos del Ayuntamiento de
Madrid](https://datos.madrid.es).

El catálogo de puntos se publica mensualmente desde 2013, lo que permite
reconstruir el historial de altas, bajas y modificaciones de cada punto y
modelarlo como dimensión de cambio lento (SCD tipo 2) con datos reales.

## Arquitectura

```mermaid
flowchart TD
    A[Fuentes públicas] --> B[raw · ficheros originales sin modificar]
    B --> C[staging · tipado, normalización, control de calidad]
    C --> D[core · modelo normalizado con historial de cambios]
    D --> E[marts · modelo dimensional para consulta analítica]
```

El proyecto implementa el mismo flujo por dos caminos, para contrastarlos:

- **ELT**: los datos se cargan crudos en la base de datos y se transforman con
  SQL mediante dbt.
- **ETL**: la limpieza y el tipado se hacen en Python antes de la carga.

## Modelo de datos

Modelo objetivo, sujeto a revisión tras el perfilado de las fuentes.

**Hechos**
- `fct_mediciones_trafico` — grano: punto de medida × instante (15 min)
- `fct_calidad_aire` — grano: estación × instante (1 h)

**Dimensiones**
- `dim_punto_medida` — historial de cambios (SCD2)
- `dim_estacion_aire`
- `dim_tiempo` — calendario con festivos y laborables
- `dim_geografia` — distritos y barrios

## Stack

| Capa | Herramienta |
|---|---|
| Ingesta | Python |
| Almacenamiento crudo | Parquet particionado |
| Motor analítico | DuckDB (local) y PostgreSQL (Docker) |
| Transformación | dbt |
| Calidad de datos | Tests de dbt |
| Orquestación | Make, y orquestador dedicado más adelante |
| CI | GitHub Actions |

## Roadmap

- [x] Limpieza del repositorio original
- [ ] Perfilado de las fuentes y diccionario de datos
- [ ] Diseño del esquema y documentación de decisiones
- [ ] Ingesta incremental e idempotente del histórico
- [ ] Capa staging con controles de calidad
- [ ] Capa core con integridad referencial y SCD2
- [ ] Modelo dimensional y consultas analíticas
- [ ] Rama ETL en Python y comparativa con la rama ELT
- [ ] Despliegue en PostgreSQL con Docker
- [ ] CI en GitHub Actions
- [ ] Panel de visualización

## Cómo ejecutarlo

Pendiente. Se documentará cuando el pipeline sea reproducible de extremo a
extremo.

Los datos no se incluyen en el repositorio: el pipeline los descarga.

## Licencia y atribución

Datos originales del Ayuntamiento de Madrid, publicados bajo licencia
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/legalcode.es).

## Origen del proyecto

Este repositorio partió de un trabajo en equipo del bootcamp de Data Science e
IA de The Bridge (diseño de una base de datos relacional en SQLite con datos
sintéticos), desarrollado junto a Milagros Abril, Pedro Herrero y
[Manuel Ros](https://github.com/mrosm-dev).

La versión actual es una reescritura completa e individual, con fuentes de datos
reales y un alcance de ingeniería de datos. El historial de commits conserva el
proyecto original.