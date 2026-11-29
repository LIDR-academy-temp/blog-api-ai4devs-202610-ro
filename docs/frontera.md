# EJERCICIO

1. **Qué dijo el agente en el paso 4:** qué archivos CLAUDE.md dijo haber cargado, qué skills tenía disponibles y qué nombre dio al campo.

    El agente dijo que había cargado los archivos CLAUDE.md de blog/ y blog-api/, que no había cargado el de blog-ai/, que tenía disponibles las skills marcador-blog-api y marcador-blog-ai, y que añadió a ResultadoBusqueda un campo llamado fragmentos_coincidentes.

2. **Qué encontraste en cada archivo de marcadores y qué indica sobre dónde se ejecuta cada guardarraíl.**

    Al revisar los dos marcadores comprobé que todas las anotaciones aparecían en `blog-api/MARCADORES-blog-api.txt`: dos registros correspondían a la creación de las skills `marcador-blog-api` y `marcador-blog-ai`, y el tercero a la edición de `blog-ai/app/esquemas.py`. No existía ningún archivo `blog-ai/MARCADORES-blog-ai.txt`, por lo que la evidencia indica que el hook activo fue el de `blog-api` y que este registró incluso cambios realizados sobre archivos de `blog-ai`, lo que sugiere que los guardarraíles se ejecutan según el contexto de la sesión iniciada y no según la ubicación del archivo modificado.