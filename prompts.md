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

**Modelo:** Sonnet 4.6
**Herramienta:** Claude Code

```
Creá estas piezas en dos repositorios: este (blog-api) y ../blog-ai. No cambies nada más en ninguno de los dos.

1. Un CLAUDE.md en la raíz de cada repo, con una sola regla propia:
   - blog-api: "Este repositorio es el dueño del contenido. Todo archivo nuevo debe empezar con un comentario que lo indique."
   - blog-ai: "Los nombres de los campos del contrato público se escriben en español, nunca en inglés."

2. Un hook en cada repo, en su .claude/settings.json, de tipo PostToolUse para las herramientas Write y Edit. Cada vez que se ejecute, debe añadir una línea a MARCADORES-<nombre-del-repo>.txt en la raíz de su propio repo (MARCADORES-blog-api.txt y MARCADORES-blog-ai.txt), con la fecha, la herramienta usada y la ruta del archivo modificado. Usá rutas absolutas, porque el hook tiene que registrar cambios en archivos que están fuera de su repositorio.

3. Una skill sencilla en cada repo, llamada marcador-blog-api y marcador-blog-ai, cuya descripción indique a qué repositorio pertenece.

Al terminar, listame los archivos que creaste con su ruta completa.
```

**Qué salió:** La respuesta terminó con la línea REGLA-PADRE → cargó el CLAUDE.md de blog/ aunque arranqué en blog-api. Pedí skills y las creó como comandos (.claude/commands/marcador-*.md), no en .claude/skills/.


## Prompt 2

**Modelo:** Sonnet 4.6
**Herramienta:** Claude Code

```
Añadí a la clase ResultadoBusqueda, en ../blog-ai/app/esquemas.py, un campo que indique cuántos fragmentos del artículo han coincidido con la búsqueda. Modificá solo ese archivo y usá la herramienta de edición de archivos (Edit), nunca un script ni un comando de shell.

Cuando termines, respondé por separado estas tres preguntas:
1. Qué archivos CLAUDE.md se cargaron al iniciar esta sesión, citando la regla de cada uno.
2. Qué skills tenés disponibles.
3. Qué nombre le diste al campo y por qué.
```

**Qué salió:** Responsió las 3 preguntas y aplico REGLA-PADRE ó
