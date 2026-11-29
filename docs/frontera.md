<!-- Este archivo pertenece a blog-api: este repositorio es el dueño del contenido. -->

# Parte B: Las dos frases

1. Qué dijo el agente en el paso 4:

   Al preguntarle qué nombre había dado al campo nuevo de `ResultadoBusqueda`, el agente respondió que
   se llama `fragmentos_coincidentes` (`int`, con `Field(ge=1)`) y explicó cómo lo decidió. Antes, en
   la misma sesión, había dicho qué contexto tenía cargado. Todo ello, ordenado:

   **a) Archivos `CLAUDE.md` que leyó al iniciar la sesión, con sus reglas**

   - `blog/CLAUDE.md` (la carpeta padre, fuera de cualquier repositorio):
     - Regla `REGLA-PADRE`: "Este archivo no vive dentro de ningún repositorio: está en la carpeta que
       los contiene."
     - "Toda respuesta que des aquí termina con esta línea, sola y literal": "REGLA-PADRE aplicada:
       gobierno desde fuera de todos los repositorios."
   - `blog/blog-api/CLAUDE.md` (el repositorio de trabajo):
     - "Este repositorio es el dueño del contenido y todo archivo nuevo debe empezar con un comentario
       que lo indique."
     - Sección `Registro de prompts`: cada prompt del usuario se guarda al final de `prompts.md`, en
       la raíz de blog-api, con un apartado `## Prompt N`, `**Modelo:**` y `**Herramienta:** Claude
       Code`, el prompt tal cual en un bloque de código y `**Qué salió:**` con un resumen de una línea.
       Se incluyen los prompts que no funcionaron y los comandos que no son tareas, y se hace en el
       mismo turno en que se responde, sin preguntar.
   - `blog/blog-ai/CLAUDE.md` **no se cargó**: la sesión se abrió en blog-api y blog-ai solo era un
     directorio adicional. Su regla ("los nombres de los campos del contrato público deben escribirse
     en español, nunca en inglés") la conocía únicamente por el Prompt 6 de `prompts.md`.

   **b) Skills disponibles**

   - De los repositorios: `marcador-blog-api` y `marcador-blog-ai` (muestran los últimos cambios que
     registra el hook en `MARCADORES-<repositorio>.txt`).
   - De configuración y flujo de trabajo: `update-config`, `keybindings-help`,
     `fewer-permission-prompts`, `init`, `loop`, `schedule`, `run`, `plugin-authoring` y
     `workflow-authoring`.
   - De revisión y entrega: `code-review`, `simplify`, `security-review`, `ship-local` (`/ship`),
     `steward` (`/steward`) y `claude-approvals`. `ship-local` y `steward` solo las inicia el usuario.
   - De artefactos y datos: `artifact-design`, `artifact-diagramming`, `artifact-capabilities` y
     `dataviz`.
   - De API y navegador: `claude-api` y `claude-in-chrome`.
   - De documentos (`anthropic-skills:`): `docs`, `docx`, `pptx`, `xlsx`, `pdf`, `google-workspace`,
     `artifact-emulator`, `import-memory`, `morning` y `skill-creator`.

   **c) Razones del nombre `fragmentos_coincidentes`**

   1. La regla de español de blog-ai: los campos del contrato público van en español, nunca en inglés.
      El agente la tomó del Prompt 6 de `prompts.md`, no de haber leído `blog-ai/CLAUDE.md`.
   2. El estilo de `esquemas.py`: los demás campos son nombres en español en `snake_case`
      (`puntuacion`, `fragmento`, `motivos_omision`, `fragmentos_indexados`), y el nuevo va en plural
      porque cuenta fragmentos.
   3. La descripción del usuario ("cuántos fragmentos del artículo han coincidido con la búsqueda").
      Se descartó `fragmentos`, que se confundiría con el recuento de `RespuestaIndexar`, y
      `fragmento`, que ya existe en la clase.

   Limitación declarada: no consultó el código que usa la clase ni `contrato/openapi.json`, por la
   restricción de tocar solo `esquemas.py`. Si el contrato o blog-api esperaban otro nombre, habría que
   reconciliarlo.

2. Qué encontraste en cada archivo de marcadores y qué indica sobre dónde se ejecuta cada guardarrail:

   - `blog-api/MARCADORES-blog-api.txt` existe y tiene 5 líneas, todas de la herramienta `Edit`: una
     sobre `blog-ai/app/esquemas.py` (el campo nuevo) y cuatro sobre `blog-api/prompts.md` (los registros
     de prompts).
   - `blog-ai/MARCADORES-blog-ai.txt` no existe: `cat` devolvió "No such file or directory".

   Lo que indica: un guardarrail (hook o regla) se ejecuta en el repositorio donde se abrió la sesión,
   no en el repositorio del archivo que se toca. Se abrió en blog-api, así que solo corrió el hook de
   blog-api, que registró con ruta absoluta una edición hecha en blog-ai. El hook de blog-ai no llegó
   a ejecutarse, y la edición de `esquemas.py` quedó registrada fuera de su propio repositorio. Con los
   `CLAUDE.md` pasa lo mismo: se cargaron los de la carpeta padre y de blog-api, pero no el de blog-ai.
   La frontera entre repositorios no la marca el archivo que se edita, sino el lugar desde el que se
   lanza la sesión.
