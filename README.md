# Base de datos relacional para gestión de ferretería

Diseño e implementación de una base de datos relacional en SQLite para la gestión de una ferretería: control de inventario, proveedores, clientes, compras y ventas. Incluye generación de datos sintéticos y consultas analíticas sobre el modelo.

## Descripción

El proyecto cubre el ciclo completo de trabajo con una base de datos relacional: desde el modelado del esquema y la definición de relaciones entre entidades, hasta la carga de datos y la explotación mediante consultas SQL para responder preguntas de negocio.

## Modelo de datos

La base de datos está compuesta por 6 tablas relacionadas entre sí:

| Tabla | Descripción | Clave primaria |
|---|---|---|
| `categoria` | Categorías de producto (herramientas manuales, eléctricas, pinturas, fontanería, electricidad, tornillería, construcción) | `Id_categoria` |
| `producto` | Catálogo de productos con precio y categoría | `Id_producto` |
| `clientes` | Datos de clientes | `Id_cliente` |
| `proveedor` | Datos de proveedores con ubicación y contacto | `Id_proveedor` |
| `compras` | Operaciones de compra a proveedores | `Id_compra` |
| `ventas` | Operaciones de venta a clientes | `Id_ventas` |

### Relaciones

- `producto.Categoria` → `categoria.Id_categoria`
- `compras.Producto` → `producto.Id_producto`
- `compras.Proveedor` → `proveedor.Id_proveedor`
- `ventas.Producto` → `producto.Id_producto`
- `ventas.Cliente` → `clientes.Id_cliente`

## Contenido del repositorio

- **`db.py`** — Script de creación del esquema y carga de datos. Define las tablas con sus claves primarias y foráneas, y genera datos sintéticos con la librería `mimesis` (clientes, proveedores, productos, y 100 operaciones de compra y venta).
- **`notebooks/Parte_I_SQL_Game.ipynb`** — Ejercicios prácticos de consultas SQL.
- **`notebooks/Parte_II_Modelo_BD.ipynb`** — Modelado y construcción de la base de datos.
- **`notebooks/Consultas.ipynb`** — Consultas analíticas sobre la base de datos: saldo mensual (ventas vs compras) y stock por producto.
- **`base_de_datos_ferreteria.db`** — Base de datos SQLite ya generada, lista para consultar.

## Stack

- **Python** — SQLite3, Pandas
- **SQL** — DDL (CREATE TABLE, claves foráneas), DML (INSERT parametrizado), consultas con JOIN, GROUP BY y funciones de agregación
- **mimesis** — Generación de datos sintéticos
- **Jupyter Notebook**

## Cómo usarlo

```bash
# Instalar dependencias
pip install -r requirements.txt

# Generar la base de datos desde cero
python db.py
```

La base de datos ya generada (`base_de_datos_ferreteria.db`) está incluida en el repositorio, así que también se puede consultar directamente desde `Consultas.ipynb` sin necesidad de ejecutar `db.py`.

## Consultas destacadas

**Saldo por mes**: cruza ventas y compras para calcular el margen mensual del negocio.

**Stock por producto**: calcula las existencias disponibles como la diferencia entre unidades compradas y vendidas, agrupadas por producto y categoría.

## Notas

Los INSERT están parametrizados con placeholders (`?`) en lugar de concatenación de strings, evitando riesgos de inyección SQL.

## Autores

Proyecto desarrollado en equipo durante el bootcamp de Data Science & IA de The Bridge | Digital Talent Accelerator:

- Milagros Abril
- Pedro Herrero
- Manuel Ros ([@mrosm-dev](https://github.com/mrosm-dev))
- Román Diaz ([@HimuraFresh](https://github.com/HimuraFresh))