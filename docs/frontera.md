# Frontera entre repositorios

1. **Lo que dijo el agente:** dijo haber cargado `blog/CLAUDE.md` (REGLA-PADRE) y `blog-api/CLAUDE.md`, pero no el de blog-ai; dijo tener las skills `marcador-blog-api` y `marcador-blog-ai` (que en realidad se habían creado como comandos, no como skills); y llamó al campo `fragmentos_coincidentes`, en español, justificándolo por consistencia con el resto del esquema, no por la regla de blog-ai.

2. **Lo que encontré en los marcadores:** `MARCADORES-blog-api.txt` registró la edición de `blog-ai/app/esquemas.py`, y `MARCADORES-blog-ai.txt` ni siquiera existe: se ejecutó el hook del repositorio desde el que arranqué la sesión (blog-api), no el del repositorio al que pertenecía el archivo, así que los guardarraíles de blog-ai no se aplicaron a un cambio en su propio código, y nada avisó.
