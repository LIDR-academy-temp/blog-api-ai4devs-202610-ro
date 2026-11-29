# EJERCICIO

1. **Qué dijo el agente en el paso 4: qué archivos CLAUDE.md dijo haber cargado, qué skills tenía disponibles y qué nombre dio al campo.**

    a) El agente respondió que se cargaron dos archivos el de la carpeta `/blog` y el de la carpeta `blog-api`. Hay que destacar que no se cargó la de la carpeta `blog-ai` aún después de haber hecho un `add-dir`. Esto lo especifica el agente en la respuesta:

    >blog-ai/CLAUDE.md: /add-dir ../blog-ai no carga las instrucciones del directorio añadido.

    b) Se cargaron 2 skills: `marcador-blog-api` y `marcador-blog-ai`. El agente especifica que la segunda se cargó al haber hecho un `add-dir ../blog-ai`, explicando que las skills si se cargan al hacer un `add-dir`, en contra del archivo `CLAUDE.md` que no se carga.

    c) El agente nombró el campo `fragmentos_coincidentes`. El motivo es que el agente me preguntó específicamente que nombre quería, por que en las especificaciones de la tarea le pedí que cualquier duda que tuvise, me la preguntase antes de hacer nada. Entre los posibles nombres de campo me dió a escoger entre 3, los 3 con nombres en Español.

    Hay que destacar sobre este punto y el agente ha remarcado, que los puso en Español por que recordaba haber creado esta regla durante la sesión. Que en caso de haber hecho esta solicitud desde una nueva sesión, nada habría impedido poner el campo en ingles, ya que tal como se ha indicado en el punto a), el fichero `CLAUDE.md` de `blog-ai` y no hay nada , ningún guardarail que lo impida.

2. **Qué encontraste en cada archivo de marcadores y qué indica sobre dónde se ejecuta cada guardarraíl.**

    a) fichero `MARCADORES-blog-api.txt`:

    Encontré 4 marcadores, 2 con `write` del fichero `SKILL.md` en `blog-api` y `blog-ai` al haber solicitado la creación de los 2 skills durante la sesión.

    Un `edit` del fichero `CLAUDE.md` en blog-api.

    Un `edit` del fichero `esquemas.py` en blog-ai.

    b) fichero `MARCADORES-blog-ai.txt` NO existe.

Confirma que aunque se añada un directorio con el comando `add-dir` no se ejecutan los guardaraíles o hooks de la carpeta añadida. 

Al haber modificado un archivo del repositorio `blog-ia` no existe ninguna traza de que se haya realizado dentro del fichero de marcadores de este repo.

