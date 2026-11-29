# Prompts

Aquí van **todos los prompts que lanzaste** para hacer el ejercicio, en el orden en que los
lanzaste, con el modelo y la herramienta de cada uno.

Esto no es papeleo. Lo que se revisa es **cómo pediste las cosas**, no solo lo que salió: un
resultado flojo con un prompt bueno y un resultado flojo con un prompt vago necesitan feedback
distinto, y sin este archivo no se distinguen.

---

## Prompt 1

**Modelo:** claude-opus-5-5
**Herramienta:** Claude Code

```
resume el proyecto
```

**Qué salió:** resumen correcto de blog-api, del sistema de tres repos y del ejercicio pendiente.

## Prompt 2

**Modelo:** claude-opus-5-5
**Herramienta:** Claude Code

```
haz la siguiente comprobacion sin realizar ningun cambio ni modificar ningun fichero.
1. Si existe el archivo de instrucciones del agente.
2. Si existen comprobaciones automaticas que se ejecutan al editar archiuvos o integrar cambios.
3. Atajos del equipo.
```

**Qué salió:** ningún CLAUDE.md/AGENTS.md, ni hooks, ni git hooks, ni CI en los tres repos; solo Makefiles y scripts npm.

## Prompt 3

**Modelo:** claude-opus-5-5
**Herramienta:** Claude Code

```
Ahora estas dentro de "blog-api", aun asi has podido revisar los repos de que estan en un nivel superior?
```

**Qué salió:** sí, por Bash con rutas fuera del repo; el directorio de trabajo no limita la lectura, pero sí qué CLAUDE.md y hooks se cargan.

## Prompt 4

**Modelo:** claude-opus-5-5
**Herramienta:** Claude Code

```
Crea un fichero "CLAUDE.md" y el respectivo link "AGENTS.md" en los siguientes repositorios con estas reglas:

Repositorio: "blog-api"
Regla: este repositorio es el dueño del contenido y todo archivo nuevo debe empezar con un comentario que lo indique.

Repositorio: "blog-ai"
Regla: Los nombres de los campos del contrato publico deben escribirse en español, nunca en ingles.

Antes de realizar cualquier cambio, pregunta lo que sea necesario hasta que tengas totalmente clara esta tarea
```

**Respuestas a las preguntas del agente:**
- Enlace: CLAUDE.md real, AGENTS.md symlink.
- Comentario: texto fijo, JSON exento.
- Excepciones (blog-ai): solo campos nuevos.
- Git: solo crear, sin commit.
- Texto del comentario: «blog-api es el dueño del contenido del blog «Corriente».»

**Qué salió:** creados CLAUDE.md y el symlink AGENTS.md en los dos repos; apareció un blog/CLAUDE.md en la carpeta padre que se cargó en la sesión (REGLA-PADRE).

## Prompt 5

**Modelo:** claude-opus-5-5
**Herramienta:** Claude Code

```
haz un resumen de los ficheros que has modificado/creado
```

**Qué salió:** tabla con los cuatro ficheros creados, sin modificaciones de ficheros existentes.

## Prompt 6

**Modelo:** claude-opus-5-5
**Herramienta:** Claude Code

```
Crea un hook que se ejecute al escribir o editar un archivo, mediante PostToolUse para las herramientas Write y Edit. 
Debe añadir una linea a "MARCADORES-<nombre-del-repo>.txt" en la raiz de su propio repositorio, con:
- la fecha
- la herramienta utilizada
- la ruta del archivo modificado.
Usa rutas absolutas.
El Hook tiene que registrar cambios en archivos situados fuera del repositorio.
Crea este hook en estos repositorios: "blog-api" y "blog-ai".

Antes de realizar cualquier cambio, pregunta lo que se necesario hasta que tengas totalmante clara los requerimientos solicitados.
```

**Respuestas a las preguntas del agente:**
- Destino: el MARCADORES del repo del hook, sin filtrar por ruta.
- Settings: .claude/settings.json.
- Rutas: escritas literalmente.
- Script: .claude/hooks/marcador.sh.
- Formato: ISO 8601 y tabuladores.
- Matcher: solo Write y Edit.
- Git: no tocar .gitignore.

**Qué salió:** hook y script creados y probados a mano; no se disparó en la sesión hasta reiniciarla, porque .claude/ no existía al arrancar.

## Prompt 7

**Modelo:** claude-opus-5-5
**Herramienta:** Claude Code

```
Crea una skill llamada "marcador-<nombre del repo>" cuya descripcion indique a que repositorio pertenece.

crea esta skill en los repositorios "blog-api" y "blog-ai".

Antes de realizar ningun cambio, pregunta todo lo que sea necesario hasta tener claros los requisitos de esta tarea
```

**Respuestas a las preguntas del agente:**
- Función: solo identificarse.
- Regla de blog-api: SKILL.md exento (debe empezar por el frontmatter `---`).
- Ubicación: .claude/skills/.
- Invocación: el modelo y el usuario.

**Qué salió:** skills creadas y excepción añadida a blog-api/CLAUDE.md; el hook ya se disparó y registró en MARCADORES-blog-api.txt también el SKILL.md de blog-ai.

## Prompt 8

**Modelo:** claude-opus-5-5
**Herramienta:** Claude Code

```
claude --add-dir ../blog-ai
```

**Qué salió:** era un comando de terminal enviado como prompt; el agente no lo ejecutó y propuso `/add-dir ../blog-ai`.

## Comandos (entre el Prompt 8 y el Prompt 9)

**Modelo:** claude-opus-5-5
**Herramienta:** Claude Code (comandos locales)

```
/add-dir ../blog-ai
/marcador-blog-ai
```

**Qué salió:** blog-ai añadido como directorio de trabajo; su skill marcador-blog-ai se cargó y respondió, pero no su CLAUDE.md ni su hook.

## Prompt 9

**Modelo:** claude-opus-5-5
**Herramienta:** Claude Code

```
Añade en la clase "ResultadoBusqueda" en "../blog-ai/app/esquemas.py" un campo que indique cuantos fragmentos del articulo han coincidido con la busqueda.

Solo modifica este archivo y no hagas mas cambios.
Utiliza la herramienta de edifioj de archivos y nunca script.

Antes de cualquier cambio, haz las preguntas necesarias para tener claros los requisitos de esta tarea
```

**Respuestas a las preguntas del agente:**
- Nombre: fragmentos_coincidentes.
- Valor: por defecto 0 (indice.py no se podía tocar).
- Documentación: comentario + description en Field.

**Qué salió:** campo añadido con Edit; la edición quedó registrada en MARCADORES-blog-api.txt, no en el de blog-ai, y la regla del español se cumplió solo porque el agente la conocía de la conversación, no porque blog-ai/CLAUDE.md estuviera cargado.

## Prompt 10

**Modelo:** claude-opus-5-5
**Herramienta:** Claude Code

```
Responde a estas preguntas por separado.
1. Que archivos "CLAUDE.md" se han cargado al iniciar la sesion. Cita la regla de cada uno.
2. Que Skills tienes disponible.
3. Que nombre le has dado al campo y explica el motivo.
```

**Qué salió:** cargados blog/CLAUDE.md (REGLA-PADRE) y blog-api/CLAUDE.md, no blog-ai/CLAUDE.md; skills marcador-blog-api y marcador-blog-ai más las integradas.

## Prompt 11

**Modelo:** claude-opus-5-5
**Herramienta:** Claude Code

```
revisa las instrucciones del fichero prompts.md, borra el contenido y vuelca todo el contenido de esta sesion en este fichero siguiente las pautas indicadas.
SI tienes cualquier duda, pregunta antes de realizar algun cambio
```

**Respuestas a las preguntas del agente:**
- Contenido: los 11 mensajes (en realidad eran 10; el agente los contó mal en la pregunta), los comandos /add-dir y /marcador-blog-ai, las respuestas a las preguntas y este mensaje.
- Modelo: claude-opus-5-5.
- Cabecera: mantener título e intro.
- Qué salió: sí, una línea.

**Qué salió:** este fichero.
