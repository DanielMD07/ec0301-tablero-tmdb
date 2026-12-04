# EC.03.01 - Evaluacion: tablero publicado con tu propia API

Tablero en Streamlit que consume la API de TMDB (The Movie Database),
endpoint `/discover/movie`, con filtros, indicadores y graficas que
reaccionan a lo que elige quien lo usa.

## Que trae

- Filtros en la barra lateral: paginas a pedir, votos minimos, rango de
  fechas de estreno, orden de la peticion e idioma original (al menos tres
  cambian de verdad lo que se grafica).
- Indicadores: numero de peliculas, calificacion promedio, idiomas
  distintos, mediana de votos.
- 4 graficas, tres tipos de pregunta: distribucion de calificaciones,
  comparacion por idioma, relacion votos-calificacion y evolucion por anio.
- Manejo de errores sin pantalla roja (token invalido, API caida, sin datos).
- Consulta cacheada con `@st.cache_data`.
- Tabla de datos y boton para descargar el CSV filtrado.

## 1. Consigue tu API key

1. Crea una cuenta gratis en https://www.themoviedb.org
2. Ve a tu perfil > Configuracion > API (https://www.themoviedb.org/settings/api)
3. Copia la "API Key (v3 auth)". No pide tarjeta de credito.

## 2. Ponla en el proyecto (nunca en el codigo)

Crea la carpeta `.streamlit` junto a `dashboard.py` y dentro un archivo
`secrets.toml` (usa `secrets.toml.ejemplo` como plantilla):

```toml
tmdb_token = "pega-aqui-tu-api-key"
```

Ese archivo esta en `.gitignore` y **nunca** se sube al repositorio.

## 3. Corre el dashboard

```bash
pip install -r requirements.txt
streamlit run dashboard.py
```

## 4. Publicarlo en Streamlit Community Cloud

1. Sube este repositorio a GitHub como **publico**, sin `.streamlit/secrets.toml`.
2. En https://share.streamlit.io crea la app señalando el repositorio, la
   rama y `dashboard.py` como archivo principal.
3. En la seccion **Secrets** de la app, pega la misma linea
   (`tmdb_token = "..."`).
4. Abre la liga desde el celular con datos moviles (no wifi) para confirmar
   que esta publicada.

Si el token llegara a subirse por error, borrarlo del repo no basta (queda
en el historial de git): hay que revocarlo en TMDB y generar uno nuevo antes
de entregar.
