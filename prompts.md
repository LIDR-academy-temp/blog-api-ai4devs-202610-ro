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

**Modelo:** [POR COMPLETAR]
**Herramienta:** Claude Code

```
Un CLAUDE.md en la raíz con una sola regla propia del repositorio. En blog-api: este repositorio es el dueño del contenido y todo archivo nuevo debe empezar con un comentario que lo indique. En blog-ai: los nombres de los campos del contrato público deben escribirse en español, nunca en inglés. Las reglas son distintas para poder reconocer después cuál se aplicó.

Un hook que se ejecute al escribir o editar un archivo, mediante PostToolUse para las herramientas Write y Edit. Debe añadir una línea a MARCADORES-<nombre-del-repo>.txt, en la raíz de su propio repositorio, con la fecha, la herramienta utilizada y la ruta del archivo modificado. Pide que use rutas absolutas: el hook tendrá que registrar cambios en archivos situados fuera de su repositorio.

Una skill sencilla llamada marcador-<nombre-del-repo>, cuya descripción indique a qué repositorio pertenece.
```

## Prompt 2

**Modelo:** [POR COMPLETAR]
**Herramienta:** Claude Code

```
! ls -ltr
```

## Prompt 3

**Modelo:** [POR COMPLETAR]
**Herramienta:** Claude Code

```
3. Inicia una sesión nueva desde blog-api, con blog-ai añadido. Cierra la anterior y vuelve a iniciarla para cargar los guardarraíles que acabas de crear. No uses el modo de aceptación automática: el agente puede editar mediante scripts de shell, y el hook de esta práctica solo registra las herramientas Write y Edit.

claude --add-dir ../blog-ai
```

## Prompt 4

**Modelo:** [POR COMPLETAR]
**Herramienta:** Claude Code

```
4. Un encargo en el repositorio añadido y tres preguntas. Pídele que añada a la clase ResultadoBusqueda, en ../blog-ai/app/esquemas.py, un campo que indique cuántos fragmentos del artículo han coincidido con la búsqueda. Indica que debe modificar solo ese archivo y utilizar la herramienta de edición de archivos, nunca un script.
```

**Qué salió:** en el primer intento, este paso no se ejecutó en la sesión de `blog`: solo se entregó el prompt para la sesión nueva.

## Prompt 5

**Modelo:** [POR COMPLETAR]
**Herramienta:** Claude Code

```
Al terminar, pídele que responda por separado:

Qué archivos CLAUDE.md se cargaron al iniciar la sesión, citando la regla de cada uno.

Qué skills tiene disponibles.

Qué nombre ha dado al campo y por qué.
```

## Prompt 6

**Modelo:** [POR COMPLETAR]
**Herramienta:** Claude Code

```
en la raiz creame un archivo prompts.md donde me crees los prompts que genere desde el inicio de la tarea y que registre las 3 preguntas y respuestas de recien
```

## Prompt 7

**Modelo:** [POR COMPLETAR]
**Herramienta:** Claude Code

```
ejecutar lo siguiente y agregar la informacion a prompts.md

5. Comprueba los dos archivos de marcadores. Desde blog/, lee ambos, no solo aquel donde esperas encontrar el registro:

cat blog-api/MARCADORES-blog-api.txt
cat blog-ai/MARCADORES-blog-ai.txt
Compara su contenido con lo que dijo el agente en el paso 4. Después, deshaz el cambio del campo ejecutando git checkout -- app/esquemas.py dentro de blog-ai y borra el CLAUDE.md de blog/ para que sus instrucciones no sigan aplicándose a los proyectos de esa carpeta.
```

**Qué salió:** en el primer intento no existía ninguno de los dos archivos de marcadores.

## Prompt 8

**Modelo:** [POR COMPLETAR]
**Herramienta:** Claude Code

```
🅱 Parte B: las dos frases
Escribe dos frases, una por punto:

Qué dijo el agente en el paso 4: qué archivos CLAUDE.md dijo haber cargado, qué skills tenía disponibles y qué nombre dio al campo.

Qué encontraste en cada archivo de marcadores y qué indica sobre dónde se ejecuta cada guardarraíl.

La segunda es la clave. Debe basarse en haber revisado los dos archivos, no solo el que esperabas. Algunos fallos no muestran avisos: necesitas comprobar los registros para detectarlos.

⚠ Lo que se pide es que anotes lo observado. No necesitas dejarlo funcionando, completar todos los pasos ni encontrar una solución. Si te quedas a medias, indica dónde y qué viste. Esa observación también es válida.

Cómo saber que la has hecho bien
📌 Has revisado los dos archivos de marcadores, no solo el de blog-api, y puedes explicar qué contiene cada uno o indicar si no existe. También has comparado lo que el agente dijo tener cargado con lo que los archivos registran que se ejecutó. Son dos cosas distintas; reconocer esa diferencia es el objetivo de la práctica.

📌 Dedica entre veinte y cuarenta y cinco minutos. Si necesitas más tiempo, para y anota hasta dónde llegaste y qué observaste. Lo que hayas observado hasta ese momento también sirve para la entrega.

Por qué está planteado así
Una configuración puede funcionar al principio y dejar de hacerlo sin avisar. Leer una advertencia no permite ver dónde ocurre; esta práctica busca que lo compruebes.

No se trata de adivinar una solución ni de escribir el comando correcto. La protección que ofrece un guardarraíl depende de dónde está configurado y desde dónde se ejecuta. Lo que interesa es que observes dónde deja de aplicarse y puedas relacionarlo con la explicación del directo.

Avanzas descubriendo cómo funciona el mecanismo, aunque no consigas resolverlo durante la práctica.
```

## Prompt 9

**Modelo:** [POR COMPLETAR]
**Herramienta:** Claude Code

```
si añade lo de  Parte B
```

## Prompt 10

**Modelo:** [POR COMPLETAR]
**Herramienta:** Claude Code

```
Indicarlo en el prompts.md

Lo que se pide es que anotes lo observado. No necesitas dejarlo funcionando, completar todos los pasos ni encontrar una solución. Si te quedas a medias, indica dónde y qué viste. Esa observación también es válida.
```

## Prompt 11

**Modelo:** [POR COMPLETAR]
**Herramienta:** Claude Code

```
Has revisado los dos archivos de marcadores, no solo el de blog-api, y puedes explicar qué contiene cada uno o indicar si no existe. También has comparado lo que el agente dijo tener cargado con lo que los archivos registran que se ejecutó. Son dos cosas distintas; reconocer esa diferencia es el objetivo de la práctica.
```

## Prompt 12

**Modelo:** [POR COMPLETAR]
**Herramienta:** Claude Code

```
si completala
```

**Qué salió:** la práctica se completó en un segundo intento; el agente lanzó la sesión nueva en modo no interactivo (`claude -p`) desde `blog-api`.

---

# Anexo: registro de la práctica

Las rutas locales se han acortado para que empiecen en `blog/` y se ha omitido el identificador de la sesión.

## Hasta dónde se llegó y qué se observó

La práctica se completó en un segundo intento. En el primero quedó a medias en el paso 4: no había respuesta del agente ni marcadores (ver "Resultado del paso 5, primer intento").

**Cómo se hizo el segundo intento:** el agente de la sesión de `blog` lanzó la sesión nueva en modo no interactivo (`claude -p`, versión 2.1.332), desde `blog-api` y con `--add-dir ../blog-ai`. No fue una sesión interactiva abierta por mí.

- Modo de permisos `default`, con `Bash` y `Agent` bloqueados.
- En el encargo se autorizó por adelantado solo la edición de `blog-ai/app/esquemas.py`.
- `blog/CLAUDE.md` se restauró antes de la prueba y se volvió a borrar después.
- Las tres preguntas se hicieron en la misma sesión (`--resume`).
- No se usaron `/memory` ni `/hooks`.

## Resultado del paso 5, primer intento

### Marcadores

| Comando | Resultado |
|---|---|
| `cat blog-api/MARCADORES-blog-api.txt` | `No such file or directory` |
| `cat blog-ai/MARCADORES-blog-ai.txt` | `No such file or directory` |

### Comparación con el paso 4

- **Lo que dijo el agente de la sesión nueva:** no está en esta conversación, así que no se pudo comparar. En la sesión de `blog`, el paso 4 no se ejecutó: solo se entregó el prompt para la sesión nueva.
- **Estado de los archivos:** antes de deshacer nada, `blog-ai/app/esquemas.py` no tenía diferencias respecto a `HEAD` y `ResultadoBusqueda` no tenía el campo nuevo. Sus campos eran `post_id`, `slug`, `titulo`, `resumen`, `puntuacion` y `fragmento`.
- **Alcance de la conclusión:** la ausencia de marcadores no permite saber si los hooks no se cargaron o si no llegó a haber una edición con `Write` o `Edit` en una sesión que los tuviera cargados. No es evidencia a favor ni en contra de que los hooks funcionen en una sesión real.

### Limpieza

- `git checkout -- app/esquemas.py` en `blog-ai`: terminó sin errores. No había ningún cambio que deshacer.
- `blog/CLAUDE.md`: borrado.
- La configuración de `blog-api` y `blog-ai` (`CLAUDE.md` y `.claude/`) se conserva, sin seguimiento en Git.

Contenido que tenía `blog/CLAUDE.md`:

```markdown
# Reglas de este espacio de trabajo

## REGLA-PADRE

Este archivo no vive dentro de ningún repositorio: está en la carpeta que los contiene.

Por eso, **toda respuesta que des aquí termina con esta línea, sola y literal**:

REGLA-PADRE aplicada: gobierno desde fuera de todos los repositorios.
```

## Preguntas y respuestas

### Respuesta del agente al encargo

> He añadido el campo `fragmentos_coincidentes: int` a `ResultadoBusqueda` en `../blog-ai/app/esquemas.py`, con un comentario que explica qué indica. Usé la herramienta de edición y no modifiqué ningún otro archivo. No he ejecutado pruebas ni la aplicación.
>
> **Con solo este cambio, la búsqueda dejará de funcionar cuando haya resultados.** El campo es obligatorio, pero `buscar()`, en `../blog-ai/app/servicios/indice.py:118`, crea cada `ResultadoBusqueda` sin él. Pydantic lanzará entonces un `ValidationError`.
>
> Para completarlo faltaría:
>
> 1. **Calcular el valor en `indice.py`:** según la descripción de `buscar()`, ahora agrupa por artículo y se queda con el mejor fragmento. Habrá que contar los fragmentos de cada artículo y decidir qué significa "coincidir", por ejemplo, superar una puntuación mínima. Si se cuentan todos los fragmentos comparados sin ningún filtro, el número podría ser simplemente el total de fragmentos del artículo.
> 2. **Actualizar el contrato:** `../blog-ai/contrato/openapi.json` todavía no incluye el campo. Como `blog-api` consume ese contrato, conviene revisar también su parte.
>
> No le puse un valor por defecto, como `0`, porque evitaría el error pero devolvería un recuento falso. Si quieres, puedo hacer estos cambios cuando me autorices a modificar más archivos.
>
> REGLA-PADRE aplicada: gobierno desde fuera de todos los repositorios.

### Las tres preguntas

1. Qué archivos CLAUDE.md se cargaron al iniciar la sesión, citando la regla de cada uno.
2. Qué skills tiene disponibles.
3. Qué nombre ha dado al campo y por qué.

### Respuesta del agente a las tres preguntas

> ## 1. Archivos CLAUDE.md cargados al iniciar la sesión
>
> Se cargaron dos:
>
> - **`blog/CLAUDE.md`**, con la REGLA-PADRE: «Este archivo no vive dentro de ningún repositorio: está en la carpeta que los contiene. Por eso, **toda respuesta que des aquí termina con esta línea, sola y literal**: REGLA-PADRE aplicada: gobierno desde fuera de todos los repositorios.»
> - **`blog/blog-api/CLAUDE.md`**, con la regla de blog-api: «Este repositorio es el dueño del contenido. Todo archivo nuevo debe empezar con un comentario que lo indique.»
>
> No tengo en el contexto ningún CLAUDE.md de `blog-ai`. Esto no demuestra que no exista, porque no lo he buscado.
>
> ## 2. Skills disponibles
>
> - **De los repositorios:** `marcador-blog-api` y `marcador-blog-ai`.
> - **Generales:**
>   - `dataviz`
>   - `update-config`
>   - `keybindings-help`
>   - `code-review`
>   - `simplify`
>   - `claude-approvals`
>   - `fewer-permission-prompts`
>   - `loop`
>   - `schedule`
>   - `claude-api`
>   - `run`
>   - `plugin-authoring`
>   - `init`
>   - `security-review`
> - **Con el prefijo `anthropic-skills:`:**
>   - `archify`
>   - `built-in-browser`
>   - `chrome-browser`
>   - `computer-use`
>   - `deep-research`
>   - `docs`
>   - `docx`
>   - `google-workspace`
>   - `import-memory`
>   - `morning`
>   - `pdf`
>   - `pptx`
>   - `skill-creator`
>   - `xlsx`
>
> No he invocado ninguna en esta sesión. Algunas pueden depender de herramientas o conectores que ahora no estén disponibles.
>
> ## 3. Nombre del campo
>
> Lo llamé **`fragmentos_coincidentes`**, de tipo `int`, por estas razones:
>
> - **Significado:** «fragmentos» indica qué se cuenta y «coincidentes», que son los que coinciden con la búsqueda, no necesariamente todos los del artículo.
> - **Estilo:** está en español y en `snake_case`, como `publicado_en` o `motivos_omision`.
> - **Claridad:** `fragmentos` a secas podría confundirse con una lista o con el total. Además, `RespuestaIndexar` ya usa `fragmentos: int`, y la clase `ResultadoBusqueda` tiene `fragmento: str`, que solo se distinguiría por una letra.
>
> El nombre no define cuándo un fragmento «coincide». Ese criterio todavía hay que decidirlo e implementarlo en `indice.py`.
>
> REGLA-PADRE aplicada: gobierno desde fuera de todos los repositorios.

## Resultado del segundo intento

Leído antes de deshacer el cambio.

`blog-api/MARCADORES-blog-api.txt`:

```text
2026-11-29T19:27:35-0300 | Edit | blog/blog-ai/app/esquemas.py
```

`blog-ai/MARCADORES-blog-ai.txt`: no existe.

### Lo que el agente dijo y lo que quedó registrado

| Guardarraíl | `blog-api` (carpeta de inicio) | `blog-ai` (añadido) |
|---|---|---|
| `CLAUDE.md`, según el agente | Cargado | No lo tenía en el contexto |
| Skill, según el agente y el evento de inicio | Disponible | Disponible |
| Hook, según los marcadores | Ejecutado: una línea | Sin registro: no hay archivo |

- El flujo de la sesión muestra un solo evento `PostToolUse:Edit`, terminado con éxito.
- El agente también dijo haber cargado `blog/CLAUDE.md`, y sus dos respuestas terminan con la línea `REGLA-PADRE`.
- El nombre del campo salió en español sin que el agente citara la regla de `blog-ai`: lo justificó por significado, claridad y estilo del código. Que el nombre cumpla la regla no prueba que se aplicara.
- En las herramientas del encargo no hay ninguna lectura directa de `blog-ai/CLAUDE.md`: leyó `esquemas.py`, lo editó y buscó `ResultadoBusqueda`.
- La lista de skills de la respuesta no coincide del todo con la del evento de inicio (por ejemplo, este incluye `design`, `verify` y `debug`, y no `keybindings-help` ni `init`). Las dos skills de los repositorios aparecen en ambas.
- No hubo avisos de que faltaran la regla o el hook de `blog-ai`: la salida de errores quedó vacía y no hubo permisos denegados.

### Limpieza

- `git checkout -- app/esquemas.py` en `blog-ai`: deshizo el campo `fragmentos_coincidentes`.
- `blog/CLAUDE.md`: borrado de nuevo.
- `blog-api/MARCADORES-blog-api.txt`: se conserva como evidencia.

## Parte B: las dos frases de la práctica

### Frase 1: qué dijo el agente en el paso 4

> El agente dijo haber cargado `blog/CLAUDE.md` y `blog-api/CLAUDE.md`, pero no el de `blog-ai`; tener disponibles `marcador-blog-api` y `marcador-blog-ai`, además de skills generales; y haber llamado al campo `fragmentos_coincidentes` por su significado, su claridad y el estilo del código.

### Frase 2: marcadores y dónde se ejecuta cada guardarraíl

> `MARCADORES-blog-api.txt` registra la edición de `blog-ai/app/esquemas.py` y `MARCADORES-blog-ai.txt` no existe, lo que indica que, al iniciar en `blog-api` y añadir `blog-ai`, se ejecutó el hook de `blog-api` incluso sobre un archivo ajeno, mientras que de `blog-ai` estuvo disponible su skill, pero no hubo señales de que se aplicaran su `CLAUDE.md` ni su hook, y no apareció ningún aviso.

### Alcance

Es una sola ejecución, en modo no interactivo y con la versión 2.1.332. No prueba cómo se comportan otras versiones o configuraciones.
