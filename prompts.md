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
crea Una skill sencilla llamada marcador-<nombre-del-repo>, cuya descripción indique a qué repositorio pertenece.
```

**Qué salió:** la skill `marcador-blog-api` ya existía; no se cambió nada.

## Prompt 2

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
añade para consultar el proyecto de blog-ai
```

**Qué salió:** el agente preguntó dónde añadirlo e interrumpí la pregunta.

## Prompt 3

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
el proyecto blog-ai esta subiendo un nivel la carpeta actual
```

**Qué salió:** el modo automático bloqueó el cambio en `.claude/settings.json`; el agente propuso `/add-dir`.

## Prompt 4

**Modelo:** Opus 5.5
**Herramienta:** Claude Code (comando local, no llega al modelo como petición)

```
/add-dir ../blog-ai
```

**Qué salió:** añadió `blog-ai` a la sesión y apareció la skill `marcador-blog-ai`.

## Prompt 5

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
añade en la clase ResultadoBusqueda de la ruta /blog-ai/app/esquemas.py un campo que indique cuántos fragmentos del artículo han coincidido con la búsqueda debes modificar solo ese archivo y utilizar la herramienta de edición de archivos, nunca un script.
```

**Qué salió:** añadió `fragmentos_coincidentes`; el hook de `blog-api` registró la edición y el de `blog-ai` no.

## Prompt 6

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
Qué archivos CLAUDE.md se cargaron al iniciar la sesión, citando la regla de cada uno.
```

**Qué salió:** citó el de la carpeta padre y el de `blog-api`; el de `blog-ai` no se cargó al inicio.

## Prompt 7

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
Qué skills tiene disponibles.
```

**Qué salió:** listó, entre otras, `marcador-blog-api` y `marcador-blog-ai`.

## Prompt 8

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
Qué nombre ha dado al campo y por qué.
```

**Qué salió:** explicó `fragmentos_coincidentes` por la regla del español, que había leído por Bash.

## Prompt 9

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
git checkout -b frontera-fmj
```

**Qué salió:** creó la rama en `blog-ai`, que era el directorio de trabajo en ese momento.

## Prompt 10

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
mkdir -p docs
```

**Qué salió:** creó la carpeta en `blog-ai`, no en `blog-api`.

## Prompt 11

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
la necesito en blog-api
```

**Qué salió:** creó `docs` en `blog-api` y quitó la carpeta vacía de `blog-ai`.

## Prompt 12

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
la rama que has creado esta en blog-ai o en blog-api
```

**Qué salió:** en `blog-ai`; la de `blog-api` ya existía.

## Prompt 13

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
elimina la de blog-ai porque no es necesaria, quedate apuntado a s7/start q ya existe
```

**Qué salió:** borró la rama sin perder cambios y volvió a `s7/start`.

## Prompt 14

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
crea en la carpeta docs q acabas de crear el archivo frontera.md
```

**Qué salió:** creó `docs/frontera.md` en `blog-api` con el comentario exigido y un título.

## Prompt 15

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
añade los prompts a prompts.md
```

**Qué salió:** rellenó este archivo con los prompts de la sesión.
