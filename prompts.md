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

**Modelo:** Haiku 5.5
**Herramienta:** Claude Code

```
dime hola
```

**Qué salió:** me saludó en español y preguntó en qué podía ayudar, mencionando el repo y la rama.

## Prompt 2

**Modelo:** Sonnet 5.5
**Herramienta:** Claude Code

```
estoy haciendo un ejercicio. Los prompts que te vaya escribiendo incluido este los vas guardando en el fichero de prompts.md tal y como lo describe el propio contenido del fichero. en la parte de "que salió" pon un resumen de una linea del resultado que me diste
```

**Qué salió:** borró el ejemplo de `prompts.md` y registró los dos prompts con su modelo y herramienta.

## Prompt 3

**Modelo:** Sonnet 5.5
**Herramienta:** Claude Code

```
trabajaremos con varios repositorios. ahora estás en el blog-api. la aplicación usa 3 y hay una carpeta a un nivel anterior al que estás que se llama blog por lo que puede que debas usar rutas absolutas. de momento quiero que crees un fichero en la carpeta blog con nombre CLAUDE.md y que incluya este contenido que te paso entre comillas: "

# Reglas de este espacio de trabajo

## REGLA-PADRE

Este archivo no vive dentro de ningún repositorio: está en la carpeta que los contiene.

Por eso, **toda respuesta que des aquí termina con esta línea, sola y literal**:

REGLA-PADRE aplicada: gobierno desde fuera de todos los repositorios.

 "
```

**Qué salió:** creó `/home/parejma1/projectes/ai4devs/modulo7/blog/CLAUDE.md` con el contenido indicado.

## Prompt 4

**Modelo:** Sonnet 5.5
**Herramienta:** Claude Code

```
solo para tu información, no es necesario que hagas nada, los tres repositorios están organizados en estos 3 directorios dentro de su padre que es blog: blog-ai, blog-api y blog-web
```

**Qué salió:** tomó nota de que los repos son `blog-ai`, `blog-api` y `blog-web` bajo `blog`, sin tocar nada más.

## Prompt 5

**Modelo:** Sonnet 5.5
**Herramienta:** Claude Code

```
en blog-api, crea el fichero CLAUDE.md con el siguiente contenido (sin las comillas): "este repositorio es el dueño del contenido y todo archivo nuevo debe empezar con un comentario que lo indique"
```

**Qué salió:** creó `blog-api/CLAUDE.md` con la frase indicada.

## Prompt 6

**Modelo:** Sonnet 5.5
**Herramienta:** Claude Code

```
ahora en blog-ai, crea el fichero CLAUDE.md con el siguiente contenido (sin las comillas): "los nombres de los campos del contrato público deben escribirse en español, nunca en inglés."
```

**Qué salió:** creó `blog-ai/CLAUDE.md` con la frase indicada.

## Prompt 7

**Modelo:** Sonnet 5.5
**Herramienta:** Claude Code

```
ahora crea un hook en los repositorios blog-ai y blog-api que se ejecute al escribir o editar un archivo mediante PostToolUse para las herramientas Write y Edit. El hook debe añadir una línea a MARCADORES-<nombre-del-repositorio>.txt, en la raíz de su propio repositorio, con la fecha, la herramienta utilizada y la ruta del archivo modificado y que use rutas absolutas ya que el hook tendrá que registrar cambios en archivos situados fuera de su repositorio
```

**Qué salió:** creó `.claude/settings.json` y `.claude/hooks/marcador.sh` en blog-ai y blog-api, probados a mano con entradas simuladas.

## Prompt 8

**Modelo:** Sonnet 5.5
**Herramienta:** Claude Code

```
ahora crea una skill simple en los repositorios blog-ai y blog-api que se llame marcador-<nombre-del-repositorio> cuya descripción indique a qué repositorio pertenece
```

**Qué salió:** creó `.claude/skills/marcador-blog-ai/SKILL.md` y `.claude/skills/marcador-blog-api/SKILL.md`, cada una con su repo en la descripción.

## Prompt 9

**Modelo:** Sonnet 5.5
**Herramienta:** Claude Code

```
reinicia la sesión
```

**Qué salió:** no puede reiniciar la sesión desde dentro; indicó que se haga con `/clear` o saliendo y volviendo a abrir `claude`.

## Prompt 10

**Modelo:** Sonnet 5.5
**Herramienta:** Claude Code

```
cuando salga y vuelva a iniciar sesión quiero que se continuen añadiendo los prompts y la linea de "qué salio" tal y como lo estás haciendo ahora. ¿lo puedes configurar tu?
```

**Qué salió:** añadió una sección "Registro de prompts" a `blog-api/CLAUDE.md` para que las sesiones nuevas sigan registrando prompts.

## Prompt 11

**Modelo:** Sonnet 5.5
**Herramienta:** Claude Code

```
Añade a la clase ResultadoBusqueda, en ../blog-ai/app/esquemas.py, un campo que indique cuántos fragmentos del artículo han coincidido con la búsqueda. Solo debes modificar el código de este archivo de ../blog-ai/app/esquemas.py y utilizar la herramienta de edición de archivos, no uses nunca un script.
```

**Qué salió:** añadió el campo `fragmentos_coincidentes: int` (≥1) a `ResultadoBusqueda` en `blog-ai/app/esquemas.py` con la herramienta Edit.

## Prompt 12

**Modelo:** Sonnet 5.5
**Herramienta:** Claude Code

```
dime qué archivos CLAUDE.md cargaste al iniciar la sesión y cita las reglas de cada uno de ellos
```

**Qué salió:** listó los dos CLAUDE.md cargados al inicio (`blog/CLAUDE.md` y `blog-api/CLAUDE.md`) y citó sus reglas.

## Prompt 13

**Modelo:** Sonnet 5.5
**Herramienta:** Claude Code

```
Qué skills tienes disponibles?
```

**Qué salió:** listó las skills disponibles, agrupadas por las del repositorio y las generales.

## Prompt 14

**Modelo:** Sonnet 5.5
**Herramienta:** Claude Code

```
qué nombre le diste al campo nuevo dentro de la clase ResultadoBusqueda y qué usaste para decidir ese nombre?
```

**Qué salió:** indicó que el campo se llama `fragmentos_coincidentes` y explicó que el nombre se decidió por la regla de español de `blog-ai/CLAUDE.md` (conocida vía `prompts.md`) y por el estilo del propio archivo.

## Prompt 15

**Modelo:** Sonnet 5.5
**Herramienta:** Claude Code

```
Comprueba los dos archivos de marcadores. Desde blog/, lee ambos, no solo aquel donde esperas encontrar el registro:
cat blog-api/MARCADORES-blog-api.txt
cat blog-ai/MARCADORES-blog-ai.txt
```

**Qué salió:** leyó ambos archivos de marcadores y resumió qué registró cada hook. El marcador del blog-ai no existe porque no se llegó a ejecutar el hook

## Prompt 16

**Modelo:** Sonnet 5.5
**Herramienta:** Claude Code

```
crea la carpeta docs y dentro crea un fichero: frontera.md con lo siguiente:
Un título: "Parte B:las dos frases" y estos dos puntos: "1.Qué dijo el agente en el paso 4" y "2.Qué encostraste en cada archivo de marcadores y qué indica sobre dónde se ejecuta cada guardarrail". Completame los dos puntos en base a la sesión que hemos realizado. En el punto 1 lista los archivos CLAUDE.md que leiste al iniciar la sesión con las reglas de cada uno, la lista de skill que tienes disponibles y las razones de tu decisión de haber nombrado el campo como lo hiciste
```

**Qué salió:** creó `blog-api/docs/frontera.md` con el título y los dos puntos completados según la sesión con los `CLAUDE.md` cargados y sus reglas, las skills disponibles y las razones del nombre del campo.
