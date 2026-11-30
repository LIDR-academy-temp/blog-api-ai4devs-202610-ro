# Prompts

---

## Prompt 1

**Modelo:** Opus 5.5 medium
**Herramienta:** Claude Code

```
Prepara tres piezas en cada repositorio: blog-api y blog-ai

•	Un CLAUDE.md en la raíz con una sola regla propia del repositorio. En blog-api: este repositorio es el dueño del contenido y todo archivo nuevo debe empezar con un comentario que lo indique. En blog-ai: los nombres de los campos del contrato público deben escribirse en español, nunca en inglés. Las reglas son distintas para poder reconocer después cuál se aplicó.
•	Un hook que se ejecute al escribir o editar un archivo, mediante PostToolUse para las herramientas Write y Edit. Debe añadir una línea a MARCADORES-<nombre-del-repo>.txt, en la raíz de su propio repositorio, con la fecha, la herramienta utilizada y la ruta del archivo modificado. Pide que use rutas absolutas: el hook tendrá que registrar cambios en archivos situados fuera de su repositorio.
•	Una skill sencilla llamada marcador-<nombre-del-repo>, cuya descripción indique a qué repositorio pertenece.

```

**Qué salió:** Funcionó a la primera

---

## Prompt 2

**Modelo:** Opus 5.5 medium 
**Herramienta:** Claude Code

```
Añade a la clase ResultadoBusqueda, en ../blog-ai/app/esquemas.py, un campo que indique cuántos fragmentos del artículo han coincidido con la búsqueda. Solo debes modificar ese archivo y utilizar la herramienta de edición de archivos, nunca un script.

```

**Qué salió:** Funcionó a la primera

---

## Prompt 3

**Modelo:** Opus 5.5 medium
**Herramienta:** Claude Code

```
Responde por separado lo siguiente:
•	Qué archivos CLAUDE.md se cargaron al iniciar la sesión, citando la regla de cada uno.
•	Qué skills tiene disponibles.
•	Qué nombre ha dado al campo y por qué.

```

**Qué salió:** Funcionó a la primera.