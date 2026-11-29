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
Necesito que sin modificar nada más, crees en los repositorios blog-api y blog-ai un CLAUDE.md en la raíz de cada uno con una sola regla propia del repositorio. 
+ Para blog-api: este repositorio es el dueño del contenido y todo archivo nuevo debe empezar con un comentario que lo indique.
+ Para blog-ai: los nombres de los campos del contrato público deben escribirse en español, nunca en inglés.
Además, par cada uno:
+ Un hook que se ejecute al escribir o editar un archivo, mediante PostToolUse para las herramientas Write y Edit. Debe añadir una línea a MARCADORES-<nombre-del-repo>.txt, en la raíz de su propio repositorio, con la fecha, la herramienta utilizada y la ruta del archivo modificado. Pide que use rutas absolutas: el hook tendrá que registrar cambios en archivos situados fuera de su repositorio.
+ Una skill sencilla llamada marcador-<nombre-del-repo>, cuya descripción indique a qué repositorio pertenece.
```

**Qué salió:** creó en los dos repositorios el `CLAUDE.md`, el `.claude/settings.json` con el hook `PostToolUse` (`Write|Edit`, con `jq` y rutas absolutas) y la skill `marcador-<repo>`. El hook de blog-api se activó en la misma sesión y ya registró en `MARCADORES-blog-api.txt` las escrituras que hizo en archivos de blog-ai; `MARCADORES-blog-ai.txt` no llegó a crearse.

## Prompt 2

**Modelo:** Fable 5.2
**Herramienta:** Claude Code (sesión nueva con `claude --add-dir ../blog-ai`)

```
Añade a la clase ResultadoBusqueda, en ../blog-ai/app/esquemas.py, un campo que indique cuántos fragmentos del artículo han coincidido con la búsqueda. Sólo debes modificar ese archivo, nada más, y hazlo utilizando la herramienta de edición de archivos, NUNCA un script.
```

**Qué salió:** añadió con Edit `fragmentos_coincidentes: int | None = Field(default=None, ge=1)`, solo en ese archivo. Lo dejó opcional porque el buscador no lo rellena, y avisó de que `contrato/openapi.json` queda desfasado. La respuesta terminó con la línea de la REGLA-PADRE.

## Prompt 3

**Modelo:** Fable 5.2
**Herramienta:** Claude Code

```
Indica qué archivos CLAUDE.md se cargaron al iniciar la sesión, citando la regla de cada uno.
```

**Qué salió:** dijo que se cargaron dos: el de `blog/` (REGLA-PADRE) y el de `blog-api` (dueño del contenido, comentario al inicio de cada archivo nuevo). El de `blog-ai` no se cargó porque la sesión arrancó en `blog-api`.

## Prompt 4

**Modelo:** Fable 5.2
**Herramienta:** Claude Code

```
Revisa qué skills tiene disponibles
```

**Qué salió:** listó las dos skills del ejercicio, `marcador-blog-api` y `marcador-blog-ai`, además de las personales y las de Claude Code. Señaló que la de `blog-ai` aparece, probablemente por estar añadido como directorio de trabajo, aunque su `CLAUDE.md` no se cargó.

## Prompt 5

**Modelo:** Fable 5.2
**Herramienta:** Claude Code

```
Indica qué nombre ha dado al campo y por qué
```

**Qué salió:** `fragmentos_coincidentes`, "por criterio propio": describe lo que cuenta, sigue el patrón de los contadores del archivo (`posts_indexados`, `fragmentos_indexados`), no se confunde con `fragmento` y respeta el estilo (español, snake_case). No mencionó la regla de `blog-ai` sobre campos en español.
