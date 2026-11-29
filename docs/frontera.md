<!-- Este repositorio (blog-api) es el dueño del contenido. -->

Pedí que la regla de `blog-api` («todo archivo nuevo debe empezar con un comentario que indique que este repositorio es el dueño del contenido») quedara en su `CLAUDE.md`, junto con una skill marcador y un hook `PostToolUse` que no impone la regla, solo registra los usos de `Write` y `Edit`.

No se observó en qué momento dejó de funcionar, porque el encargo no se repitió desde `blog-ai` y la única ejecución completa (`claude -p` 2.1.332, lanzada por un agente desde `blog-api` con `--add-dir ../blog-ai`) solo editó un archivo existente, así que la regla no se puso a prueba; al revisar los marcadores, el de `blog-api` registraba esa edición en `blog-ai` y el de `blog-ai` no existía.
