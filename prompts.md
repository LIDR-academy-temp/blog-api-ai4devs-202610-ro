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

**Qué salió:** creó CLAUDE.md, hook y skill en los dos repos; la skill quedó como marcadorblog-api y marcadorblog-ai porque mi prompt omitio el guion; despues renombre las carpetas a mano a marcador-<repo>.

## Prompt 2

**Modelo:** Opus 5.5 Claude Pro
**Herramienta:** Claude Code

```
Claude añade a la clase ResultadoBusqueda, en ../blog-ai/app/esquemas.py, un campo que indique cuantos fragmentos
  del articulo coincidieron con la busqueda. Modifica solo ese archivo y usa la herramienta de edicion de archivos,
  nunca un script
```

**Qué salió:** añadio fragmentos_coincidentes (int, por defecto 1) en esquemas.py con la herramienta Edit, sin calcular el valor ni regenerar el contrato.

## Prompt 3

**Modelo:** Opus 5.5 Claude Pro
**Herramienta:** Claude Code

```
 Claude responde por separado: 1. que archivos CLAUDE.md se cargaron al iniciar la sesion, citando la regla de cada
  uno. 2. que skills tienes disponibles. 3. que nombre diste al campo y porque.
```

**Qué salió:** dijo haber cargado el CLAUDE.md de blog/ y el de blog-api, ninguno de blog-ai; sus respuestas terminaron con la linea de REGLA-PADRE.

