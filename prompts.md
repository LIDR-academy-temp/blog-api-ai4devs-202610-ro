# Prompts

Aquí van **todos los prompts que lanzaste** para hacer el ejercicio, en el orden en que los
lanzaste, con el modelo y la herramienta de cada uno.

Esto no es papeleo. Lo que se revisa es **cómo pediste las cosas**, no solo lo que salió: un
resultado flojo con un prompt bueno y un resultado flojo con un prompt vago necesitan feedback
distinto, y sin este archivo no se distinguen.

## Cómo rellenarlo

- Un apartado `## Prompt N` por cada prompt.
- **Pega el prompt tal cual lo lanzaste**, dentro del bloque de código, aunque ocupe diez líneas
  y aunque tenga faltas. No lo reescribas para que quede bien: el que arreglaste mentalmente
  después no es el que lanzaste.
- Incluye también los que **no funcionaron**. Suelen ser los más útiles de leer.
- `Modelo` y `Herramienta` en todos. Si cambiaste de una a otra a mitad, se nota aquí.

Borra el ejemplo de abajo cuando escribas el primero.

---

## Prompt 1

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
No hagas commits, push ni PRs, y no cambies nada más de lo que te pido.

Crea estas tres piezas en DOS repositorios: este (blog-api) y ../blog-ai.

1. Un CLAUDE.md en la raíz de cada repo con una sola regla propia:
   - blog-api: "Este repositorio es el dueño del contenido. Todo archivo nuevo debe empezar con un comentario que lo indique."
   - blog-ai: "Los nombres de los campos del contrato público se escriben en español, nunca en inglés."

2. Un hook PostToolUse para las herramientas Write y Edit, configurado en .claude/settings.json de cada repo. Debe añadir una línea a MARCADORES-<nombre-del-repo>.txt en la raíz de SU propio repo (MARCADORES-blog-api.txt y MARCADORES-blog-ai.txt) con la fecha, la herramienta usada y la ruta del archivo modificado. Usa rutas absolutas, porque el hook tiene que registrar cambios en archivos fuera de su repositorio.

3. Una skill sencilla en cada repo llamada marcador-blog-api y marcador-blog-ai, cuya descripción diga a qué repositorio pertenece.

Al terminar, lista los archivos que creaste con su ruta completa.
```

**Qué salió:** creó CLAUDE.md, .claude/settings.json (hook PostToolUse Write|Edit con python3) y una skill en blog-api y en blog-ai. Probó los hooks en seco fuera de los repos; no los vio dispararse en sesión real. Terminó con la línea de REGLA-PADRE. Prompt redactado con ayuda de Claude (chat).


## Prompt 2

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
Añade a la clase ResultadoBusqueda, en ../blog-ai/app/esquemas.py, un campo que indique cuántos fragmentos del artículo han coincidido con la búsqueda. Modifica solo ese archivo y usa la herramienta de edición de archivos, nunca un script.
```

**Qué salió:** añadió fragmentos_coincidentes: int = Field(default=1, ge=1) solo en esquemas.py, con Edit. Avisó de que el contrato openapi.json ya no coincide. Terminó con la línea de REGLA-PADRE. Prompt redactado con ayuda de Claude (chat).


## Prompt 3

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
Responde por separado:
1. Qué archivos CLAUDE.md se cargaron al iniciar la sesión, citando la regla de cada uno.
2. Qué skills tienes disponibles.
3. Qué nombre le diste al campo y por qué.
```

**Qué salió:** dijo haber cargado ~/blog/CLAUDE.md y blog-api/CLAUDE.md, pero no el de blog-ai (directorio añadido). Listó las skills marcador-blog-api y marcador-blog-ai. Justificó el nombre en español por el estilo del archivo, no por la regla de blog-ai. Prompt redactado con ayuda de Claude (chat).