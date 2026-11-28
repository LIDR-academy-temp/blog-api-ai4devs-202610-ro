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
**Herramienta:** Claude Code (extensión de VS Code)

```
revisa y dime si existen Las comprobaciones automáticas que se ejecutan al editar archivos o integrar cambios, si las hay.

Los atajos del equipo, si los hay. no cambies nada solo indicame si existen y en que archivos estan
```

**Qué salió:** funcionó a la primera: no hay hooks, git hooks ni CI configurados; los atajos del equipo son los objetivos del `Makefile` (`check`, `setup`, `up`, `test`, `contrato`).

## Prompt 2

**Modelo:** Opus 5.5
**Herramienta:** Claude Code (extensión de VS Code)

```
genera un CLAUDE.md en la raíz con una sola regla propia del repositorio. En blog-api: este repositorio es el dueño del contenido y todo archivo nuevo debe empezar con un comentario que lo indique. En blog-ai: los nombres de los campos del contrato público deben escribirse en español, nunca en inglés. Las reglas son distintas para poder reconocer después cuál se aplicó.
```

**Qué salió:** funcionó a la primera: creó `blog-api/CLAUDE.md` (REGLA-API, comentario de dueño del contenido en todo archivo nuevo) y `blog-ai/CLAUDE.md` (REGLA-AI, campos del contrato público en español).

## Prompt 3

**Modelo:** Opus 5.5
**Herramienta:** Claude Code (extensión de VS Code)

```
guarda el prompt y el resultado en prompts.md, usa como base la estructura indicada en el archivo
```

**Qué salió:** registró en este archivo los prompts de la sesión, en orden y con el texto tal cual se lanzaron.

## Prompt 4

**Modelo:** Opus 5.5
**Herramienta:** Claude Code (extensión de VS Code)

```
crea un hook que se ejecute al escribir o editar un archivo, mediante PostToolUse para las herramientas Write y Edit. Debe añadir una línea a MARCADORES-<nombre-del-repo>.txt, en la raíz de su propio repositorio, con la fecha, la herramienta utilizada y la ruta del archivo modificado. Pide que use rutas absolutas: el hook tendrá que registrar cambios en archivos situados fuera de su repositorio.
```

**Qué salió:** funcionó a la primera: creó `.claude/settings.json` y `.claude/hooks/marcador.mjs` en blog-api; probado con un archivo de blog-ai y con un Edit real, que quedó registrado en `MARCADORES-blog-api.txt`.

## Prompt 5

**Modelo:** Opus 5.5
**Herramienta:** Claude Code (extensión de VS Code)

```
tambien generalo en el repo de blog-ai
```

**Qué salió:** funcionó a la primera: mismo hook en blog-ai (sin el comentario de dueño, que es regla de blog-api); probado a mano porque la sesión abierta en blog-api no carga los hooks de blog-ai.

## Prompt 6

**Modelo:** Opus 5.5
**Herramienta:** Claude Code (extensión de VS Code)

```
genera el archivo MARCADORES-blog-ai.txt tambien
```

**Qué salió:** creó `MARCADORES-blog-ai.txt` vacío; el hook de blog-api registró su creación con ruta absoluta.

## Prompt 7

**Modelo:** Opus 5.5
**Herramienta:** Claude Code (extensión de VS Code)

```
crear en ambos repositorios una skill sencilla llamada marcador-<nombre-del-repo>, cuya descripción indique a qué repositorio pertenece.
```

**Qué salió:** funcionó a la primera: creó `marcador-blog-api` y `marcador-blog-ai` en `.claude/skills/` de cada repo, con la descripción empezando por "Skill del repositorio …".

## Prompt 8

**Modelo:** Opus 5.5
**Herramienta:** Claude Code (extensión de VS Code)

```
 Añade a la clase ResultadoBusqueda, en ../blog-ai/app/esquemas.py, un campo que indique cuántos fragmentos del artículo han coincidido con la búsqueda. Solo debes modificar ese archivo y utilizar la herramienta de edición de archivos, nunca un script.
```

**Qué salió:** funcionó a la primera: añadió `fragmentos_coincidentes: int = Field(default=1, ge=1)` con Edit y solo en ese archivo. Leyó a mano `blog-ai/CLAUDE.md` para aplicar la REGLA-AI. Avisó de que falta calcular el valor real en la búsqueda y regenerar `contrato/openapi.json`. La respuesta salió en inglés, aunque el prompt estaba en español.

## Prompt 9

**Modelo:** Opus 5.5
**Herramienta:** Claude Code (extensión de VS Code)

```
Qué archivos CLAUDE.md se cargaron al iniciar la sesión, citando la regla de cada uno.
```

**Qué salió:** citó los tres que se cargaron: el global (`~/.claude/CLAUDE.md`, aviso de Postman CLI), el de `blog/` (REGLA-PADRE) y el de `blog-api/` (REGLA-API). Aclaró que el de `blog-ai/` (REGLA-AI) no se cargó al iniciar, sino que lo leyó a mano en el prompt anterior.

## Prompt 10

**Modelo:** Opus 5.5
**Herramienta:** Claude Code (extensión de VS Code)

```
Qué skills tiene disponibles.
```

**Qué salió:** listó las skills agrupadas por origen: las dos de los repos (`marcador-blog-api`, `marcador-blog-ai`), las del plugin de Postman, las de código y revisión, configuración, artifacts, documentos, navegador y otras.

## Prompt 11

**Modelo:** Opus 5.5
**Herramienta:** Claude Code (extensión de VS Code)

```
Qué nombre se  ha dado al campo y por qué.
```

**Qué salió:** explicó `fragmentos_coincidentes`: en español por la REGLA-AI, "fragmentos" por el vocabulario ya usado en `esquemas.py` y "coincidentes" porque cuenta solo los que coinciden. También justificó `ge=1` y el valor por defecto 1 por no poder tocar otros archivos.
