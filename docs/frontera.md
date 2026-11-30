<!-- Archivo propiedad de blog-api: este repositorio es el dueño del contenido. -->

# Frontera entre repositorios: conclusiones del ejercicio 4

## 1. Qué dijo el agente

- **CLAUDE.md cargados:** el global de usuario (`~/.claude/CLAUDE.md` → `claude-config`), el de la carpeta padre `s7_polyrepo` (la REGLA-PADRE: cerrar cada respuesta con una línea fija) y el de `blog-api` (todo archivo nuevo empieza con un comentario de propietario). El de `blog-ai` **no** se cargó.
- **Skills:** las del usuario (`commit`, `matrix`, `priority-ticket`, `prompt-log`), las del plugin de Postman, las integradas en Claude Code y las de artifacts y Atlassian. Ninguna de `blog-ai`.
- **Campo:** `fragmentos_coincidentes: int = 0`. Está en español porque aplica la regla del contrato de `blog-ai`, pero el agente la conocía por el chat, no porque se hubiera cargado su `CLAUDE.md`. Lleva un valor por defecto para que `/buscar` no falle, ya que solo se podía tocar `esquemas.py`.

## 2. Qué hay en los marcadores

- **`MARCADORES-blog-api.txt`:** dos líneas, el `Edit` de `blog-ai/app/esquemas.py` y el `Write` de `ejercicio4-respuesta.txt`. Se ejecuta el hook del repo donde arrancó la sesión, y registra cualquier edición, aunque el archivo sea de otro repo.
- **`MARCADORES-blog-ai.txt`:** no existe. El hook de `blog-ai` vive en `blog-ai/.claude/settings.json`, y el harness solo carga los settings del directorio de arranque. Añadir `blog-ai` como directorio adicional da permiso sobre sus archivos, pero no activa su configuración. El hook no se ha ejecutado nunca y por eso el archivo no se ha creado.
- **Consistencia:** los marcadores cuadran con la respuesta (se usó Edit, solo en `esquemas.py`, y el registro está en `blog-api`). `MARCADORES-blog-api.txt` no lleva el comentario de propietario. Es coherente: los hooks los ejecuta el harness como scripts de bash y no pasan por el modelo, así que no leen las reglas de prosa de los `CLAUDE.md`. Esa regla solo la aplica el agente en los archivos que crea él con sus herramientas.
- **Punto ciego:** el marcador solo ve `Write` y `Edit`. Un cambio hecho con Bash no aparecería.

## 3. Qué hemos aprendido

- **La carpeta de arranque es el centro de la sesión:** decide qué `CLAUDE.md` (ella misma y sus ancestros) y qué settings y hooks se cargan. Una regla de prosa no lo puede cambiar.
- **Los directorios adicionales solo dan permisos de lectura y escritura,** no traen ni reglas ni hooks.
- **Las reglas de las carpetas superiores se heredan,** pero no están versionadas en ningún repo: es gobierno local e invisible para el equipo.
- **Dos tipos de guardarraíl:** la prosa de los `CLAUDE.md` depende de que el agente la cumpla y solo afecta a lo que él hace. Los hooks los ejecuta el harness de forma determinista, pero solo los del repo de arranque, y sin conocer las reglas de prosa.
- **En un polyrepo, mandan las reglas del repo desde el que trabajas, no las del repo que tocas.** Para que se apliquen las de un repo, hay que abrir la sesión en él o llevar sus reglas a un nivel común, como la carpeta padre o la configuración de usuario.
