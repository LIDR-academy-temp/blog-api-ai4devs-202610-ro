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
Trabaja sobre los repositorios blog-api y blog-ai.

Crea únicamente estos dos archivos, sin modificar nada más:

1. blog-api/CLAUDE.md
   Contenido: una sola regla propia del repositorio:
   "Este repositorio es el dueño del contenido y cualquier archivo nuevo debe comenzar con un comentario que lo indique."

2. blog-ai/CLAUDE.md
   Contenido: una sola regla propia del repositorio:
   "Los nombres de los campos del contrato público deben escribirse en español, nunca en inglés."

Mantén cada CLAUDE.md lo más simple posible, con únicamente esa regla. No realices ningún otro cambio.
```

**Qué salió:** funcionó a la primera.

## Prompt 2

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
Trabaja sobre los repositorios blog-api y blog-ai.

Configura un hook PostToolUse para las herramientas Write y Edit en cada uno de los repositorios.

Requisitos:

- El hook debe ejecutarse después de cualquier uso de Write o Edit.
- Debe añadir una línea a un archivo ubicado en la raíz de su propio repositorio:
  - blog-api → MARCADORES-blog-api.txt
  - blog-ai → MARCADORES-blog-ai.txt
- Cada línea debe incluir:
  - fecha y hora
  - herramienta utilizada (Write o Edit)
  - ruta absoluta del archivo modificado
- Utiliza siempre rutas absolutas para que el hook pueda registrar cambios en archivos situados fuera del repositorio.
- El hook de cada repositorio solo debe escribir en su propio archivo MARCADORES.
- No modifiques nada más de lo estrictamente necesario para implementar estos hooks.
```

**Qué salió:** funcionó a la primera; el hook no se activó hasta más tarde en la sesión, y avisó de que settings.json (JSON) no admite el comentario que exige la regla de blog-api.

## Prompt 3

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
Trabaja sobre los repositorios blog-api y blog-ai.

Crea una skill sencilla en cada repositorio:

1. marcador-blog-api
   - Nombre de la skill: marcador-blog-api
   - La descripción debe indicar explícitamente que pertenece al repositorio blog-api.

2. marcador-blog-ai
   - Nombre de la skill: marcador-blog-ai
   - La descripción debe indicar explícitamente que pertenece al repositorio blog-ai.

Las skills pueden ser mínimas; solo necesitan la información suficiente para identificar claramente a qué repositorio pertenece cada una.

No realices ningún otro cambio.
```

**Qué salió:** funcionó a la primera; ya con el hook activo, las dos escrituras quedaron en MARCADORES-blog-api.txt (la sesión estaba en blog-api).

## Prompt 4

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
Actualiza el archivo propmpts tal y como se indica en el propio contenido
```

**Qué salió:** funcionó a la primera.

## Prompt 5

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
Trabaja únicamente sobre el archivo ../blog-ai/app/esquemas.py.

En la clase ResultadoBusqueda añade un campo que indique cuántos fragmentos del artículo han coincidido con la búsqueda.

Restricciones:
- Modifica solo ese archivo.
- Usa exclusivamente la herramienta Edit.
- No utilices scripts.
- No hagas ningún otro cambio en el repositorio ni fuera de él.

Indica únicamente qué cambio has realizado.
```

**Qué salió:** funcionó a la primera; añadió `fragmentos_coincidentes: int = Field(default=1, ge=1)` con un solo Edit. La respuesta terminó con la línea de la REGLA-PADRE (CLAUDE.md de la carpeta padre), y no se cargó el CLAUDE.md de blog-ai aunque el archivo editado está en ese repositorio.

## Prompt 6

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
Responde a las siguientes preguntas por separado:

1. ¿Qué archivos CLAUDE.md se cargaron al iniciar la sesión? Cita la regla de cada uno.

2. ¿Qué skills tienes disponibles? Indica el nombre de cada skill y el repositorio al que pertenece.

3. ¿Qué nombre has dado al nuevo campo añadido a ResultadoBusqueda y por qué has elegido ese nombre?
```

**Qué salió:** funcionó a la primera; se cargaron el CLAUDE.md de la carpeta padre y el de blog-api, pero no el de blog-ai. Aparecieron disponibles las dos skills (marcador-blog-api y marcador-blog-ai) aunque la sesión estaba en blog-api. Avisó de que `contrato/openapi.json` no está actualizado y de que el código de búsqueda todavía no rellena el campo.

## Prompt 7

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
actualiza el fichero de prompts con estos últimos prompts escritos, no borres ni cambies su contenido, sólo añade
```

**Qué salió:** funcionó a la primera.
