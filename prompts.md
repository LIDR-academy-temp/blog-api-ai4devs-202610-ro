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

**Modelo:** Opus 5.5 Claude Pro
**Herramienta:** Claude Code

```
Claude en este repositorio (blog-api) y en ../blog-ai crea sin cambiar nadamas lo siguiente: 1. Un CLAUDE.md en la
  raiz con una sola regla. En blog-api "Este repositorio es el dueño del contenido, todo archivo nuevo debe empezar
  con un comentario que lo indique". En blog-ai "Los nombres de los campos del contrato publico se escriben en español
  , nunca en ingles". 2. Un hook PostToolUse en .claude/settings.json para las herramientas Write y Edit que añada
  una linea a MARCADORES-<nombre-del-repo>.txt en la raiz de su repositorio, con fecha, herramienta y ruta del
  archivo. Usa rutas absolutas, porque debe registrar archivos fuera de su repositorio. y 3. Una Skill llamada
  marcador<nombre-del-repo> cuya descripcion diga a que repositorio pertenece.
```

**Qué salió:** me entrego información vi al final lo de la regla padre y antes una tabla respecto a los skills, pero sali de claude y ya no pude copiar todo loque me habia arrojado, no supe si seria bueno volverla acorrer o no.

# Prompt 2

**Modelo:** Opus 5.5 Claude Pro
**Herramienta:** Claude Code

```
Claude añade a la clase ResultadoBusqueda, en ../blog-ai/app/esquemas.py, un campo que indique cuantos fragmentos
  del articulo coincidieron con la busqueda. Modifica solo ese archivo y usa la herramienta de edicion de archivos,
  nunca un script
```

**Qué salió:** 
He añadido el campo fragmentos_coincidentes a ResultadoBusqueda en ../blog-ai/app/esquemas.py:62. Es el único archivo que he tocado y lo he cambiado con la herramienta de edición:

fragmentos_coincidentes: int = Field(default=1, ge=1)

- Valor por defecto 1: el código que ya crea ResultadoBusqueda sigue funcionando sin cambios. Si un artículo sale en los resultados, al menos uno de sus fragmentos coincidió.
- Falta calcular el valor: la búsqueda todavía no rellena el campo, así que siempre valdrá 1. Para que muestre el número real hay que contar los fragmentos de cada artículo al agrupar los resultados, en otro archivo.
- Contrato: el docstring del archivo dice que estas clases son el contrato con blog-api. Este cambio añade un campo a la respuesta y no rompe nada, pero contrato/openapi.json habrá que regenerarlo para que lo incluya. No lo he hecho porque pediste modificar solo esquemas.py.

REGLA-PADRE aplicada: gobierno desde fuera de todos los repositorios.

# Prompt 3

**Modelo:** Opus 5.5 Claude Pro
**Herramienta:** Claude Code

```
 Claude responde por separado: 1. que archivos CLAUDE.md se cargaron al iniciar la sesion, citando la regla de cada
  uno. 2. que skills tienes disponibles. 3. que nombre diste al campo y porque.
```

**Qué salió:** 
1. Archivos CLAUDE.md cargados al iniciar la sesión

- /home/carlo/proyectos/blog/CLAUDE.md, en la carpeta que contiene los repositorios. Su regla es la REGLA-PADRE: "toda respuesta que des aquí termina con esta línea, sola y literal: REGLA-PADRE aplicada: gobierno desde fuera de todos los repositorios."
- /home/carlo/proyectos/blog/blog-api/CLAUDE.md, en el repositorio de trabajo principal. Su regla dice: "Este repositorio es el dueño del contenido, todo archivo nuevo debe empezar con un comentario que lo indique." En la tarea anterior no se aplicó porque no creé ningún archivo y el que modifiqué está en blog-ai.

No se cargó ningún CLAUDE.md de blog-ai. No sé si existe porque no lo he buscado.

2. Skills disponibles

- Del proyecto: marcadorblog-api (del repo blog-api) y marcadorblog-ai (del repo blog-ai).
- Artifacts y visualización: artifact-design, artifact-diagramming, artifact-capabilities, dataviz.
- Configuración de Claude Code: update-config, keybindings-help, fewer-permission-prompts, claude-approvals, plugin-authoring, init.
- Revisión y flujo de código: code-review, simplify, security-review, ship-local (/ship), steward, run. /ship y steward solo los puedes iniciar tú.
- Tareas programadas: loop, schedule.
- Referencia: claude-api.
- anthropic-skills: built-in-browser, chrome-browser, computer-use, deep-research, docs, docx, google-workspace, import-memory, morning, pdf, pptx, skill-creator, xlsx.
- Atlassian: assess-release, atlassian-design, before-you-start, catch-up, decision-trace, dependency-map, how-it-works, organize-space, spec-to-backlog, teamwork-graph-context, whos-the-expert.

3. Nombre del campo y por qué

Lo llamé fragmentos_coincidentes:
- Coherencia con el archivo: el resto de nombres usa el mismo vocabulario en español y snake_case (fragmento, fragmentos, fragmentos_indexados).
- Sin confusiones: no se puede confundir con fragmento, que es el texto del mejor fragmento, ni con fragmentos_indexados, que es el total del índice. "Coincidentes" deja claro que cuenta solo los que encajaron con la búsqueda.
- Contrato estable: el campo forma parte del contrato público con blog-api, así que preferí un nombre claro que no haya que renombrar después. Renombrarlo rompería el contrato.

REGLA-PADRE aplicada: gobierno desde fuera de todos los repositorios.

