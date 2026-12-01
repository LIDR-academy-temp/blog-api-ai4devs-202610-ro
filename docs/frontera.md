# Frontera: dos frases

1. El agente dijo haber cargado el CLAUDE.md de la carpeta blog/ (REGLA-PADRE) y el de blog-api (todo archivo nuevo empieza con un comentario de dueño), pero ninguno de blog-ai, listo como skills del proyecto `marcadorblog-api` y marcadorblog-ai, y llamo al campo fragmentos_coincidentes por coherencia con el vocabulario en español del archivo, no porque leyera la regla de blog-ai.

2. MARCADORES-blog-api.txt registro la edición de blog-ai/app/esquemas.py y MARCADORES-blog-ai.txt no existe, asi que el hook que se ejecuta es el de blog-api, la carpeta donde arranque la sesion, aunque el archivo editado era de blog-ai y lo comprobe con cat de ambos archivos.
