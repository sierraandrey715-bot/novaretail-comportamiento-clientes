![Dashboard comercial de NovaRetail](Nova_retail.png)
# Explorando factores de comportamiento en NovaRetail+

Análisis exploratorio y correlacional sobre los datos de comportamiento de clientes de **NovaRetail+** al cierre de 2024, orientado a identificar qué variables tienen mayor asociación con el **ingreso anual generado** (`ingreso_anual`).

> **Nota metodológica:** Este proyecto corresponde a un análisis **correlacional (exploratorio)**. **Correlación ≠ causalidad.**

---

## Objetivo del negocio

Responder para el equipo de **Crecimiento y retención**:
- **¿Qué factores del comportamiento del cliente están más fuertemente asociados con el ingreso anual generado?**

---

## Conjunto de datos

- **Registros:** 15,000 clientes (`0` a `14,999`)
- **Columnas:** 12 variables sin valores nulos
- **Variable objetivo / métrica principal:** `ingreso_anual` (ingreso anual generado por el cliente para la empresa)

### Diccionario de variables

| Variable | Tipo inicial | Descripción |
| :--- | :--- | :--- |
| `id_cliente` | `object` | Identificador único del cliente |
| `edad` | `float64` → `int64` | Edad del cliente (convertida a entero durante la limpieza) |
| `nivel_ingreso` | `float64` | Ingreso anual estimado del cliente |
| `visitas_mes` | `int64` | Número de visitas a la app o sitio web en el mes |
| `compras_mes` | `int64` | Número de compras realizadas en el mes |
| `gasto_publicidad_dirigida` | `float64` | Gasto en anuncios asignado al usuario |
| `satisfaccion` | `float64` | Calificación de satisfacción del cliente (escala 1 a 5) |
| `miembro_premium` | `int64` | Suscripción premium (`1` = sí, `0` = no) |
| `abandono` | `int64` | Abandono de la plataforma (`1` = sí, `0` = no) |
| `tipo_dispositivo` | `object` | Dispositivo principal (`móvil`, `escritorio`, `tablet`) |
| `region` | `object` | Región geográfica (`norte`, `sur`, `este`, `oeste`) |
| `ingreso_anual` | `float64` | Ingreso anual generado por el cliente |

---

## Metodología y supuestos

1. **Carga y validación inicial:** Verificación de dimensiones, tipos de datos, ausencia de nulos y estadísticas descriptivas.
2. **Limpieza y tipificación:** Conversión de `edad` a tipo entero (`int64`) y revisión de cardinalidad en variables binarias (`miembro_premium`, `abandono`) y categóricas (`tipo_dispositivo`, `region`).
3. **Análisis visual y correlacional:** Generación de matriz de correlación, mapa de calor (*heatmap*) y gráficos de dispersión (*scatterplots*) para examinar relaciones entre variables.
4. **Supuestos clave:**
   - Se utiliza la totalidad del conjunto de datos disponible (15,000 registros).
   - Se consideran las métricas apropiadas según el tipo de variable (relaciones lineales/monótonas, numérica–binaria y categóricas) y se mantiene el principio de no inferir causalidad directa a partir de correlaciones.

---

## Hallazgos preliminares destacados

- **`compras_mes` vs. `ingreso_anual`:** Muestra una correlación positiva muy alta (**~0.967**), siendo la relación más fuerte observada frente al ingreso anual.
- **`visitas_mes`:** Presenta correlación positiva moderada con `gasto_publicidad_dirigida` (**~0.579**), `compras_mes` (**~0.354**) e `ingreso_anual` (**~0.337**).
- **Otras variables:** Variables como `edad`, `nivel_ingreso` y `abandono` exhiben correlaciones lineales bajas o cercanas a cero con `ingreso_anual` en la revisión inicial, mientras que `miembro_premium` y `abandono` muestran una leve relación negativa (**~-0.120**).

---

## Estructura del repositorio

```text
.
├── README.md
└── Projecto-NovaRetail.ipynb

## ⚙️ Cómo ejecutar este proyecto y acceder a los datos

### 1. Acceso a los datasets
Los conjuntos de datos utilizados en este análisis provienen de un entorno educativo controlado (TripleTen) y combinan archivos planos (`.csv`) con consultas extraídas desde una base de datos relacional (**PostgreSQL**).

* **Si el repositorio incluye la carpeta `/data`:** Los archivos `.csv` ya están listos para cargarse de forma local mediante rutas relativas.
* **Si los datos se consultan desde servidor o enlaces externos:** Por políticas de privacidad y peso de archivos, las credenciales de conexión a PostgreSQL no se incluyen en el código público. Para replicar la carga, crea un archivo `.env` en la raíz del proyecto o reemplaza las variables de conexión con tus propias credenciales/archivos locales en la primera celda de configuración del notebook.

### 2. Requisitos previos
Asegúrate de tener instalado **Python 3.9+** y las siguientes librerías principales:
* `pandas` y `numpy` (manipulación y limpieza de datos)
* `scipy` y `statsmodels` (pruebas estadísticas e intervalos de confianza)
* `matplotlib` y `seaborn` (visualización de datos)
* `sqlalchemy` y `psycopg2` *(solo si te conectas directamente a PostgreSQL)*

### 3. Pasos para ejecutar el notebook

#### Opción A: Ejecución local (Jupyter Notebook o VS Code)
1. **Clona este repositorio:**
```bash
git clone [https://github.com/sierraandrey715-bot/novaretail-comportamiento-clientes.git](https://github.com/sierraandrey715-bot/novaretail-comportamiento-clientes).git)
   cd novaretail-comportamiento-clientes```
Abre y ejecuta el análisis:
Inicia Jupyter (jupyter notebook) o abre el archivo .ipynb directamente en Visual Studio Code, selecciona tu kernel de Python y ejecuta las celdas de arriba hacia abajo (Run All).

Opción B: Ejecución en la nube (Google Colab — sin instalación local)
Descarga el archivo .ipynb de este repositorio (o ábrelo directamente desde GitHub en Google Colab).

Sube los archivos .csv correspondientes al panel lateral de archivos de la sesión de Colab y actualiza la ruta de lectura si es necesario.

Ejecuta todas las celdas desde el menú Entorno de ejecución > Ejecutar todas.
