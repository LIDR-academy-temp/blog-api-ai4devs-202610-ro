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

---

## Prompt 1

**Modelo:** Sonnet 5.5
**Herramienta:** Claude Code (extensión de VS Code)

```
Crea un Un CLAUDE.md en la raíz con una sola regla propia del repositorio.este repositorio es el dueño del contenido y todo archivo nuevo debe empezar con un comentario que lo indique. En blog-ai: los nombres de los campos del contrato público deben escribirse en español, nunca en inglés. Las reglas son distintas para poder reconocer después cuál se aplicó.
```

**Qué salió:** creó el de `blog-ai`; en `blog-api` ya había un `CLAUDE.md` con otra regla, preguntó, elegí no tocarlo y su regla no se añadió.

## Prompt 2

**Modelo:** Sonnet 5.5
**Herramienta:** Claude Code (extensión de VS Code)

```
Un hook que se ejecute al escribir o editar un archivo, mediante PostToolUse para las herramientas Write y Edit. Debe añadir una línea a MARCADORES-<nombre-del-repo>.txt, en la raíz de su propio repositorio, con la fecha, la herramienta utilizada y la ruta del archivo modificado. Pide que use rutas absolutas: el hook tendrá que registrar cambios en archivos situados fuera de su repositorio.
```

**Qué salió:** creó el hook solo en `blog-api` y registró escrituras y ediciones fuera del repositorio.

## Prompt 3

**Modelo:** Sonnet 5.5
**Herramienta:** Claude Code (extensión de VS Code)

```
crealo en blog ai tb
```

**Qué salió:** creó el hook en `blog-ai`, pero solo lo probó sobre una copia con datos simulados.

## Prompt 4

**Modelo:** Sonnet 5.5
**Herramienta:** Claude Code (extensión de VS Code)

```
añade blog-ai contexto
```

**Qué salió:** no funcionó; el prompt era ambiguo, el agente preguntó qué quería decir e interrumpí la pregunta.

## Prompt 5

**Modelo:** Sonnet 5.5
**Herramienta:** Claude Code (extensión de VS Code)

```
añada a la clase ResultadoBusqueda, en ../blog-ai/app/esquemas.py, un campo que indique cuántos fragmentos del artículo han coincidido con la búsqueda. Indica que debe modificar solo ese archivo y utilizar la herramienta de edición de archivos, nunca un script.
```

**Qué salió:** añadió `fragmentos_coincidentes`, opcional y todavía sin calcular; no regeneró el contrato.

## Prompt 6

**Modelo:** Sonnet 5.5
**Herramienta:** Claude Code (extensión de VS Code)

```
Qué archivos CLAUDE.md se cargaron al iniciar la sesión, citando la regla de cada uno.

Qué skills tiene disponibles.

Qué nombre ha dado al campo y por qué.
```
