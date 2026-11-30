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

**Modelo:** Claude Opus 5.5
**Herramienta:** Claude Code (extensión de VS Code), sesión abierta en `blog-api`

```
Me podrias ayudar con un resumen de este proyecto?
```

**Qué salió:** leyó el README, la estructura y el historial, y devolvió un resumen del proyecto: el stack (AdonisJS 6 + Lucid + SQLite, puerto 3402), los tres repositorios y cómo se hablan, el contrato OpenAPI con blog-ai, cómo está organizado el código, las seis reglas de negocio, cómo se levanta y en qué consiste el ejercicio. También señaló que el repo no tenía `CLAUDE.md` ni `.claude/`.

## Prompt 2

**Modelo:** Claude Opus 5.5
**Herramienta:** Claude Code (extensión de VS Code), sesión abierta en `blog-api`

```
Actualmente estamos en el proyecto y carpeta blog-api, tengo 3 proyectos, los cuales estan dentro de la carpeta que los contiene llamada blog
Necesito que crees un archivo CLAUDE.md en 2 proyectos
en blog-api necesito que tenga las siguientes reglas "repositorio es el dueño del contenido y todo archivo nuevo debe empezar con un comentario que lo indique"
en blog-ai necesito que tenga las siguientes reglas "los nombres de los campos del contrato público deben escribirse en español, nunca en inglés"
```

**Qué salió:** creó `blog-api/CLAUDE.md` (todo archivo nuevo empieza con el comentario `// blog-api: este repositorio es el dueño del contenido.`) y `blog-ai/CLAUDE.md` (los campos del contrato público van en español, con ejemplos de nombres correctos e incorrectos), cada uno con una línea que explica cómo comprobarlo. Encontró un `CLAUDE.md` que ya existía en la carpeta padre `blog/` con una "REGLA-PADRE" (terminar cada respuesta con una línea fija). No la aplicó, porque la sesión no la había cargado como instrucción, y avisó de ello. También avisó de que el propio `blog-api/CLAUDE.md` no empieza con el comentario que exige su regla.

## Prompt 3

**Modelo:** Claude Opus 5.5
**Herramienta:** Claude Code (extensión de VS Code), sesión abierta en `blog-api`

```
Ayudame a ir anotando todos los prompts en prompts.md y un pequeño resumen de lo que devolviste como resultado
```

**Qué salió:** borró el ejemplo de la plantilla y anotó en este archivo los prompts 1 a 3, tal cual se lanzaron, con el modelo, la herramienta y un resumen corto del resultado de cada uno.

## Prompt 4

**Modelo:** Claude Opus 5.5
**Herramienta:** Claude Code (extensión de VS Code), sesión abierta en `blog-api`

```
Ayudame a crear un Hook que se ejecute al escribir o editar un archivo mediante PostToolUse para las herramientas Write y Edit. Debe añadir una línea a MARCADORES-<nombre-del-repo>.txt, en la raíz de su propio repositorio, con la fecha, la herramienta utilizada y la ruta del archivo modificado, las rutas deben ser absolutas: el hook tendrá que registrar cambios en archivos situados fuera de su repositorio.
```

**Qué salió:** como no había `jq`, escribió el hook en Node: `blog-api/.claude/hooks/marcador.mjs`, registrado en `blog-api/.claude/settings.json` (PostToolUse, matcher `Write|Edit`). El script saca la raíz del repo de su propia ubicación, no de la sesión, y escribe `fecha ISO <tab> herramienta <tab> ruta absoluta` en `blog-api/MARCADORES-blog-api.txt`, también cuando el archivo tocado está en otro repo. La prueba a mano funcionó con un archivo de blog-ai y con uno de blog-api. La prueba con un Edit real no escribió nada, porque `.claude/` no existía al abrir la sesión: hay que abrir `/hooks` o reiniciar para que lo cargue.

## Prompt 5

**Modelo:** Claude Opus 5.5
**Herramienta:** Claude Code (extensión de VS Code), sesión abierta en `blog-api`

```
ayudame a crear una skill sencilla llamada marcador-<nombre-del-repo>, cuya descripción indique a qué repositorio pertenece.
```

**Qué salió:** creó `blog-api/.claude/skills/marcador-blog-api/SKILL.md`. La descripción dice que pertenece a blog-api y, al invocarla, la skill responde con una línea fija: "marcador-blog-api: skill cargada desde el repositorio blog-api.". El comentario de la regla de CLAUDE.md va justo debajo del frontmatter, porque el frontmatter tiene que ocupar la primera línea.



## Prompt 6

**Modelo:** Claude Opus 5.5
**Herramienta:** Claude Code (extensión de VS Code), sesión abierta en `blog-api`

```
Ayudame a crear una clase ResultadoBusqueda en ../blog-ai/app/esquemas.py , que incluya un campo que indique cuántos fragmentos del artículo han coincidido con la búsqueda. solo se debe modificar ese archivo y utilizar la herramienta de edición de archivos, nunca un script y ayudame a agregar esto a prompts.md
```

**Qué salió:** `ResultadoBusqueda` ya existía, así que no creó una clase nueva: le añadió el campo `fragmentos_coincidentes: int = Field(default=1, ge=1)`, en español como pide `blog-ai/CLAUDE.md`. Usó solo la herramienta Edit y no tocó ningún otro archivo de blog-ai. Le puso valor por defecto porque `app/servicios/indice.py` construye `ResultadoBusqueda` sin ese campo: siendo obligatorio, `/buscar` habría fallado. Avisó de que, hasta cambiar `indice.py`, el campo vale siempre 1, y de que hay que regenerar `contrato/openapi.json`, que es el contrato que consume blog-api.
