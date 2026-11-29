# Frontera: qué dijo el agente y qué se ejecutó de verdad

1. Desde `blog-api` con `--add-dir ../blog-ai`, el agente dijo haber cargado el `CLAUDE.md` de la carpeta padre `blog/` (REGLA-PADRE, cuya línea literal añadió al final) y el de `blog-api`, pero no el de `blog-ai`; dijo tener las skills `marcador-blog-api` y `marcador-blog-ai`; y llamó al campo `fragmentos_coincidentes`, en español, por seguir el estilo del archivo y no la regla de `blog-ai`, que no había cargado.

2. `MARCADORES-blog-api.txt` registra una sola línea, `Edit …/blog-ai/app/esquemas.py`, y `MARCADORES-blog-ai.txt` no existe, así que sobre un archivo de `blog-ai` se ejecutó el hook de `blog-api` (el repositorio desde el que arrancó la sesión) y el de `blog-ai` nunca corrió, sin ningún aviso: el hook se aplica según la carpeta de inicio y no según el repositorio del archivo, aunque las skills de `blog-ai` sí aparecieran.
