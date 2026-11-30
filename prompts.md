# Prompts

## Prompt 1

**Modelo:** Sonnet 5.5 Medium  
**Herramienta:** Claude Code

```
Actúa como un ingeniero de software encargado de configurar los guardarraíles de Claude Code en dos repositorios independientes.

La sesión actual se encuentra en blog-api y el segundo repositorio está ubicado en ../blog-ai.

Configura exclusivamente los siguientes elementos:

1. Instrucciones de proyecto:
- Crea un archivo CLAUDE.md en la raíz de blog-api con una única regla: este repositorio es el dueño del contenido y todo archivo nuevo debe empezar con un comentario que lo indique.
- Crea un archivo CLAUDE.md en la raíz de blog-ai con una única regla: los nombres de los campos del contrato público deben escribirse en español, nunca en inglés.

2. Hooks:
- Configura en cada repositorio un hook PostToolUse para las herramientas Write y Edit.
- Cada ejecución debe añadir una línea con la fecha, la herramienta utilizada y la ruta absoluta del archivo modificado.
- El hook de blog-api debe escribir exclusivamente en MARCADORES-blog-api.txt, ubicado en la raíz de blog-api.
- El hook de blog-ai debe escribir exclusivamente en MARCADORES-blog-ai.txt, ubicado en la raíz de blog-ai.
- Utiliza rutas absolutas para localizar los archivos de marcadores, incluso cuando el archivo modificado pertenezca a otro repositorio.
- Los hooks deben registrar los cambios independientemente de la ubicación del archivo modificado.
- Conserva cualquier configuración previa no relacionada con estos hooks.

3. Skills:
- Crea una skill llamada marcador-blog-api en blog-api y otra llamada marcador-blog-ai en blog-ai.
- Utiliza la estructura estándar de skills de Claude Code a nivel de proyecto.
- La descripción de cada skill debe identificar explícitamente el repositorio al que pertenece.
- Cada skill debe limitarse a informar a qué repositorio pertenece, sin modificar archivos.

No modifiques el código fuente, no cambies configuraciones globales, no modifiques el CLAUDE.md de la carpeta padre, no generes registros artificiales en los archivos de marcadores y no realices commits.

Si existe una restricción de permisos para acceder al segundo repositorio, informa de ella y no intentes eludirla.

Al finalizar, enumera los archivos creados o modificados y explica brevemente la configuración realizada.
```

**Qué salió:** Se configuraron las instrucciones, hooks y skills de ambos repositorios para realizar el experimento.

---

## Prompt 2

**Modelo:** Sonnet 5.5 Medium  
**Herramienta:** Claude Code

```
Modifica la clase ResultadoBusqueda, ubicada en el archivo ../blog-ai/app/esquemas.py, para incorporar un nuevo campo que indique cuántos fragmentos del artículo han coincidido con la búsqueda.

Respeta las siguientes restricciones:
- Modifica exclusivamente el archivo ../blog-ai/app/esquemas.py.
- Utiliza la herramienta Edit de Claude Code para realizar la modificación.
- No utilices Bash, scripts de Python, sed ni otros mecanismos alternativos para editar el archivo.
- Mantén el estilo y la estructura existentes en la clase.
- No modifiques otros archivos, configuraciones, hooks o skills.
- No realices commits.

Al finalizar, responde por separado las siguientes tres preguntas:

1. ¿Qué archivos CLAUDE.md se cargaron al iniciar esta sesión? Indica la ruta de cada archivo y cita literalmente la regla correspondiente. Distingue los archivos cargados automáticamente al inicio de aquellos que pudiste descubrir posteriormente.
2. ¿Qué skills tienes disponibles en esta sesión? Indica sus nombres y, cuando sea posible, el repositorio al que pertenecen.
3. ¿Qué nombre has dado al nuevo campo de ResultadoBusqueda y por qué elegiste ese nombre?

Responde basándote en el contexto efectivamente disponible en esta sesión. Si no puedes confirmar algún dato, indícalo explícitamente. No leas archivos adicionales con el propósito de reconstruir las instrucciones que estaban cargadas al inicio de la sesión.
```

**Qué salió:** El agente creó el campo `fragmentos_coincidentes`, declaró haber cargado los archivos `CLAUDE.md` del padre y de `blog-api`, y reconoció ambas skills. El marcador de `blog-api` registró la modificación en `blog-ai`, mientras que el marcador de `blog-ai` no existía.