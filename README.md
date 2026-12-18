# Proyecto Final Python C2 — Realista

## Introducción

El objetivo principal de este proyecto es integrar los distintos contenidos del curso C2 y aplicarlos al desarrollo de una solución web completa y funcional con Django. Para ello, el estudiante deberá implementar un sistema que combine los siguientes componentes fundamentales:

* **Framework Backend**: Desarrollo de una aplicación web con **Django**, organizada en un proyecto (`config`) y una app (`realista`), siguiendo el patrón Modelo-Vista-Plantilla visto en el temario.
* **Persistencia de Datos**: Uso de una base de datos SQLite, gestionada a través del **ORM de Django** para modelar entidades, relaciones y operaciones CRUD, con sus correspondientes migraciones.
* **Panel de Administración**: Configuración del **portal de administración** (`django.contrib.admin`) para que el personal autorizado pueda dar de alta, editar y consultar propiedades, su historial de precios y su material multimedia (fotos, planos, vídeos) sin escribir código.
* **Bootstrap de Datos**: Un *management command* propio (`seed_realista`) que inicializa la base de datos con un conjunto de datos de ejemplo, de forma reproducible e idempotente.
* **Visualización de Datos**: Uso de **Plotly** para generar gráficos interactivos embebidos en las plantillas Django: un mapa del mercado, un análisis agregado por zona/ciudad y la evolución histórica del precio de cada propiedad.
* **Interfaz visual**: Plantillas basadas en **Materialize CSS** (un framework de Material Design), con un diseño responsive de tarjetas, chips y navegación coherente en toda la aplicación.
* **Gestión de usuarios**: Registro, inicio y cierre de sesión mediante las vistas y formularios **ya incluidos en Django** (`UserCreationForm`, `LoginView`, `LogoutView`), sin necesidad de escribir formularios propios.
* **Pruebas Automatizadas**: Una batería de tests (modelos, vistas, comando de carga de datos, administración, gráficos y autenticación) ejecutable con `pytest` o con `python manage.py test`.

Este objetivo busca consolidar las competencias del nivel C2, permitiendo al estudiante demostrar su capacidad para diseñar, desarrollar e integrar una aplicación web completa con Django, aplicando buenas prácticas de persistencia, administración y visualización de datos.

---

## Escenario del Proyecto

El mercado inmobiliario es, muchas veces, opaco: resulta difícil saber si el precio de una vivienda es razonable o si ha subido o bajado con el tiempo. Un grupo de personas emprendedoras quiere cambiar esto creando **Realista** — lo contrario de "idealizar" el mercado —, una plataforma web que publica el histórico real de valoración de distintas viviendas (pisos, casas, áticos, estudios...) para que cualquier persona pueda consultarlo de forma transparente.

Como desarrollador/a asignado al proyecto, tu misión consiste en diseñar y construir con Django el backend y las vistas de esta plataforma, cubriendo las siguientes necesidades:

* Un **listado de propiedades**, con la posibilidad de filtrar por ciudad.
* Una **ficha de detalle** de cada propiedad que muestre sus características, su material multimedia (fotos, planos y vídeos) y la **evolución de su precio a lo largo del tiempo** mediante un gráfico interactivo.
* Un **análisis por zona**: no solo interesa el precio de un inmueble aislado, sino la tendencia agregada del mercado de toda una ciudad/zona (precio medio y precio medio por m² a lo largo del tiempo).
* Un **mapa del mercado** que sitúe geográficamente todas las propiedades, coloreadas según su precio actual.
* Un **portal de administración** desde el que el equipo editorial pueda gestionar las propiedades, sus precios históricos y su material multimedia.
* Una **gestión de usuarios**: cualquier visitante debe poder crear su propia cuenta y acceder/salir de ella, sin depender de que el equipo editorial la cree por él.
* Un mecanismo para **bootstrapear la base de datos** con datos de ejemplo de forma reproducible, sin depender de servicios externos.

Toda la información gestionada por la aplicación debe persistir en una base de datos gestionada mediante el ORM de Django. El código debe organizarse en modelos, vistas y plantillas claramente diferenciados, evitando concentrar toda la lógica en un único fichero.

---

## Objetivos Principales del Sistema

* Diseñar un modelo de datos en Django que represente propiedades inmobiliarias, su histórico de precios y su material multimedia.
* Configurar el panel de administración de Django para la gestión interna de los datos.
* Implementar vistas y plantillas para el listado, el detalle, el análisis por zona y el mapa de propiedades.
* Integrar **Plotly** para generar gráficos y mapas interactivos a partir de los datos del ORM, incluyendo agregaciones con **pandas** (precio medio de una zona).
* Incorporar un *management command* que inicialice la base de datos con datos de ejemplo.
* Escribir una suite de pruebas automatizadas que valide modelos, vistas, gráficos, comando de carga y configuración del admin.

---

## Arquitectura de la Solución

Para garantizar un desarrollo ordenado y alineado con las buenas prácticas de Django, la solución se organiza en un único proyecto Django (`config`) y una app (`realista`) que concentra todo el dominio del negocio:

```
config/             # Configuración del proyecto Django (settings, urls)
realista/            # App principal (con subcarpeta static/ para los recursos vendorizados)
├── models.py        # Propiedad, PrecioHistorico y Multimedia (modelos + ORM)
├── admin.py          # Registro de modelos en el panel de administración
├── views.py           # Vistas de listado, detalle, zonas y mapa
├── urls.py             # Rutas de la app
├── charts.py            # Construcción de gráficos Plotly (mapa, histórico y zona)
├── geo_utils.py          # Utilidades opcionales con GeoPandas
├── management/commands/seed_realista.py   # Bootstrap de datos de ejemplo
├── static/realista/      # CSS/JS vendorizados (Materialize, Plotly) y assets propios
├── templates/realista/     # Plantillas HTML (listado, detalle, zonas, mapa)
└── tests/                # Suite de pruebas automatizadas
```

---

### `realista.models` — Modelo de Datos y ORM

Define las entidades centrales del dominio, usando el ORM de Django:

* **`Propiedad`**: título, dirección, ciudad, tipo (piso, casa, ático, estudio), superficie, habitaciones, baños, año de construcción y coordenadas (latitud/longitud). Expone propiedades calculadas como `precio_actual` y `variacion_porcentual`.
* **`PrecioHistorico`**: un punto del histórico de precios de una propiedad en una fecha concreta, en relación `ForeignKey` con `Propiedad`.
* **`Multimedia`**: fotos, planos (imagen o PDF) y vídeos asociados a una propiedad, con validación de la extensión del archivo según su tipo en `clean()`.

Las migraciones (`realista/migrations/`) crean las tablas correspondientes en SQLite.

---

### `realista.admin` — Portal de Administración

Registra los tres modelos en `django.contrib.admin` con listados filtrables y buscables, e incluye el historial de precios y el material multimedia como *inlines* dentro de la ficha de cada propiedad (con una vista previa de imágenes), de forma que el equipo editorial pueda añadir nuevas valoraciones o documentación visual sin salir de la pantalla de edición.

---

### `realista.views` / `realista.charts` — Listado, Detalle, Zonas y Mapa

Módulo orientado a la parte pública de la plataforma:

* **Listado de propiedades** (`/`), con filtro opcional por ciudad.
* **Ficha de detalle** (`/propiedades/<id>/`), con la galería de fotos/planos/vídeo y un gráfico de líneas (Plotly) que muestra la evolución del precio de esa propiedad en el tiempo.
* **Análisis por zona** (`/zonas/` y `/zonas/<ciudad>/`): agrega con `pandas` el histórico de **todas** las propiedades de una ciudad para mostrar la tendencia del precio medio y del precio medio por m², más representativa del mercado que el histórico de un único inmueble, junto con un mapa encuadrado sobre la zona.
* **Mapa del mercado** (`/mapa/`), con un `scatter_map` de Plotly Express que sitúa todas las propiedades y las colorea según su precio actual, sin necesidad de token de Mapbox (`carto-positron` como estilo base, teselas gratuitas de CARTO pensadas para este uso; el estilo `open-street-map` se evita a propósito porque sus servidores bloquean con un 403 las consultas automatizadas de aplicaciones).

La construcción de los gráficos se aísla en `realista/charts.py`, devolviendo fragmentos HTML (`<div>` + script) listos para insertar en las plantillas con `{{ grafico|safe }}`. El JavaScript de Plotly se sirve de forma local (vendorizado en `realista/static/`), sin depender de un CDN externo.

---

### `realista.management.commands.seed_realista` — Bootstrap de la Base de Datos

Comando de gestión (`python manage.py seed_realista`) que crea un conjunto de propiedades de ejemplo (con coordenadas reales de varias ciudades españolas) junto con varios años de histórico de precios con tendencia alcista, para poder explorar la aplicación desde el primer momento. Es idempotente (se puede ejecutar varias veces sin duplicar datos) y admite `--reset` para partir de cero.

---

### `realista.geo_utils` — Para ir más allá con GeoPandas (opcional)

La aplicación web **no depende de GeoPandas** para funcionar: los mapas se generan con Plotly a partir de las coordenadas guardadas en el ORM. Sin embargo, este módulo incluye un par de funciones de ejemplo (`propiedades_a_geodataframe` y `distancia_entre_propiedades`) pensadas como **pista** para quien quiera profundizar en el análisis geoespacial visto en el temario:

* Cómo convertir un `QuerySet` de Django en un `geopandas.GeoDataFrame` con geometría de puntos.
* Cómo reproyectar coordenadas geográficas (grados) a un sistema de coordenadas métrico para calcular distancias reales entre propiedades.
* Punto de partida para análisis más avanzados: uniones espaciales (`sjoin`) con capas de barrios o distritos, mapas estáticos con `.plot()`, etc.

Si `geopandas` no está instalado, estas funciones lanzan un `ImportError` con instrucciones claras; el resto de la aplicación sigue funcionando con normalidad. Los tests correspondientes (`realista/tests/test_geo_utils.py`) se omiten automáticamente si la librería no está disponible.

---

### Gestión de usuarios (registro, login y logout)

Cualquier visitante puede crear su propia cuenta en `/cuentas/registro/` y acceder/salir de ella en `/cuentas/entrar/` y `/cuentas/salir/`. La implementación usa **únicamente** piezas ya incluidas en `django.contrib.auth` (coherente con que el temario del curso no cubre la creación de formularios propios de Django):

* `UserCreationForm` para el alta de usuarios (vista `realista.views.registro`), que además inicia sesión automáticamente tras un registro correcto.
* `django.contrib.auth.views.LoginView` / `LogoutView` para entrar y salir, con una plantilla propia (`login.html`) que reutiliza el mismo estilo Materialize que el resto del sitio.
* La barra de navegación (`base.html`) muestra "Entrar"/"Registrarse" si no has iniciado sesión, o tu nombre de usuario y un botón de salir en caso contrario; el enlace al panel de administración solo aparece para el personal (`user.is_staff`).
* Los mensajes flash de Django (`django.contrib.messages`) confirman el registro, el inicio y el cierre de sesión, traducidos a los colores de Materialize mediante `MESSAGE_TAGS` en `config/settings.py`.

No es necesario tener una cuenta para consultar el listado, el detalle, las zonas o el mapa: la gestión de usuarios se ha añadido para permitir, en el futuro, funciones que si requieran estar autenticado (p. ej. guardar favoritos), pero por ahora toda la navegación pública sigue siendo abierta.

---

## Instalación y Puesta en Marcha

El proyecto es compatible tanto con `pip` + `venv` como con [`uv`](https://docs.astral.sh/uv/), gracias al `pyproject.toml` incluido.

### Opción A: con `uv` (recomendado)

```bash
# 1. Instalar las dependencias (crea el entorno virtual .venv automáticamente)
uv sync

# Si además quieres experimentar con las utilidades opcionales de GeoPandas:
uv sync --extra geo

# 2. Aplicar las migraciones (crea la base de datos SQLite)
uv run python manage.py migrate

# 3. Bootstrapear la base de datos con datos de ejemplo
uv run python manage.py seed_realista

# 4. Crear un usuario administrador para acceder al panel de administración
uv run python manage.py createsuperuser

# 5. Arrancar el servidor de desarrollo
uv run python manage.py runserver
```

### Opción B: con `pip` + `venv`

```bash
# 1. Crear y activar un entorno virtual
python -m venv .venv
source .venv/bin/activate   # En Windows: .venv\Scripts\activate

# 2. Instalar las dependencias
pip install -r requirements.txt

# 3. Aplicar las migraciones (crea la base de datos SQLite)
python manage.py migrate

# 4. Bootstrapear la base de datos con datos de ejemplo
python manage.py seed_realista

# 5. Crear un usuario administrador para acceder al panel de administración
python manage.py createsuperuser

# 6. Arrancar el servidor de desarrollo
python manage.py runserver
```

Con el servidor en marcha, puedes visitar:

* <http://127.0.0.1:8000/> — Listado de propiedades.
* <http://127.0.0.1:8000/zonas/> — Análisis agregado por zona/ciudad.
* <http://127.0.0.1:8000/mapa/> — Mapa del mercado.
* <http://127.0.0.1:8000/admin/> — Portal de administración.

---

## Pruebas Automatizadas

El proyecto incluye una suite de tests en `realista/tests/`, organizada por área: modelos, vistas, gráficos, multimedia, comando de carga de datos y administración.

```bash
# Con pytest (recomendado)
uv run pytest        # o, sin uv: pytest

# O con el test runner propio de Django
uv run python manage.py test   # o, sin uv: python manage.py test
```

Si tienes `geopandas` instalado (`uv sync --extra geo` o `pip install geopandas`), los tests opcionales de `realista/tests/test_geo_utils.py` también se ejecutarán; en caso contrario, se omiten automáticamente.

---

## Despliegue con Docker

El proyecto incluye todo lo necesario para desplegarlo con **Docker** y **Docker Compose**, con tres contenedores separados:

```
nginx  (proxy inverso, puerto 80)  →  web (gunicorn + Django)  →  db (PostgreSQL)
```

* **`db`**: PostgreSQL 16, con sus datos persistidos en un volumen (`realista_db_data`). En este modo la app deja de usar SQLite: `config/settings.py` cambia de motor automáticamente en cuanto detecta la variable de entorno `DB_ENGINE=postgres`.
* **`web`**: la aplicación Django servida con `gunicorn` (no el servidor de desarrollo). Al arrancar, el script `despliegue/entrypoint.sh` espera a que la base de datos esté lista, aplica las migraciones, recolecta los estáticos (`collectstatic`) y, opcionalmente, carga los datos de ejemplo (`seed_realista`) si `REALISTA_SEED_DEMO=true`.
* **`nginx`**: proxy inverso que sirve directamente `/static/` y `/media/` (más eficiente que dejar que Django los sirva) y redirige el resto de peticiones al contenedor `web`.

### Puesta en marcha

```bash
# 1. Copiar la plantilla de variables de entorno y ajustarla
cp despliegue/.env.example .env
# Edita al menos DJANGO_SECRET_KEY y DB_PASSWORD antes de desplegar en serio.

# 2. Construir las imágenes y levantar los tres contenedores
docker compose up -d --build

# 3. (Opcional) Crear un usuario administrador dentro del contenedor web
docker compose exec web python manage.py createsuperuser
```

Con los contenedores en marcha, la aplicación queda disponible en <http://localhost/> (puerto configurable con `NGINX_HTTP_PORT` en `.env`). Para parar y eliminar los contenedores (conservando los datos en los volúmenes):

```bash
docker compose down
```

Para eliminar también los volúmenes (empezar desde cero, borrando la base de datos y los ficheros subidos):

```bash
docker compose down -v
```

El `Dockerfile` usa [`uv`](https://docs.astral.sh/uv/) para instalar exactamente las dependencias bloqueadas en `uv.lock`, incluido el grupo opcional `deploy` (`gunicorn` + `psycopg`, el driver de PostgreSQL) que solo hace falta en este escenario y no en desarrollo local con SQLite.

---

## Requisitos de Entrega y Demostración

La entrega final del proyecto no solo incluye el código fuente, sino también la demostración práctica y la evidencia del correcto funcionamiento de la aplicación.

---

### Código Funcional (Fork en Git)

El requisito fundamental es la entrega del código fuente completo y funcional.

* **Plataforma**: El código debe estar alojado en un repositorio Git.
* **Contenido**: El repositorio debe incluir el proyecto Django completo (`config` y `realista`), con migraciones, panel de administración, vistas, plantillas y el comando de bootstrap de datos.
* El estudiante debe incluir el fichero `requirements.txt` (o `pyproject.toml`, si usa `uv`) con todas las dependencias necesarias para ejecutar el proyecto.

---

### Pruebas Automatizadas (Obligatorio)

El repositorio debe incluir una suite de tests (`pytest` o `django.test`) que cubra, como mínimo:

* Los modelos del ORM (`Propiedad`, `PrecioHistorico`, `Multimedia`) y sus propiedades calculadas.
* Las vistas públicas (listado, detalle, zonas y mapa).
* El comando de bootstrap de datos (`seed_realista`).
* El registro de los modelos en el panel de administración.

---

### Documentación de Pruebas de Endpoints

Se deberá entregar documentación o scripts que incluyan, de forma clara y ordenada, la siguiente información para cada vista probada manualmente:

* **Ruta utilizada**: URL completa de la vista.
* **Resultado esperado**: capturas de pantalla o descripción del contenido mostrado (listado, gráfico de evolución, análisis de zona, mapa, etc.).

---

### Video Explicativo

Se requiere una demostración visual, clara y concisa de la aplicación desarrollada.

**Requisitos del video:**

* **Duración máxima**: 5 minutos.
* **Contenido**: Debe evidenciar claramente el funcionamiento completo de la aplicación: listado y filtro de propiedades, ficha de detalle con el histórico de precios y material multimedia, análisis por zona, mapa del mercado y gestión de datos desde el panel de administración.
* **Funcionamiento**: Mostrar el flujo de trabajo del sistema, desde el bootstrap de la base de datos (`seed_realista`) hasta la consulta final en el navegador.
