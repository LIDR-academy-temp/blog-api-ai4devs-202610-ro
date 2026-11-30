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

---

## Prompt 1

**Modelo:** claude-opus-5-5
**Herramienta:** Claude Code

```
Vale, vamos a trabajar sobre dos repositorios a la vez y lo haremos con los prompts en castellano. Los repositorios son blog-api y blog-ai. Como primer paso vas a crear un claude.md en la raíz con una sola regla propia de cada repositorio, que sería en blog-api. "Este repositorio es el dueño del contenido y todo archivo nuevo debe empezar con un comentario que le indique". Y en blog-ai, "los nombres de los campos del contrato público deben escribirse en español, nunca en inglés". Estamos haciendo las reglas distintas para poder reconocer cuál de ellos se ha aplicado. De esto va un poco este ejercicio, de trabajar en polyrepo y ver qué reglas se aplican dónde.
```

## Prompt 2

**Modelo:** claude-opus-5-5
**Herramienta:** Claude Code

```
Vale, lo que no entiendo es cómo lees la regla de la carpeta superior. Es decir, una sesión de Claude va asociada a una carpeta. Y obviamente aplicas las reglas que he configurado a nivel usuario para todas las sesiones de esta máquina. Pero ¿acaso también consultas a cada prompt si hay alguna regla en las carpetas superiores?
```

## Prompt 3

**Modelo:** claude-opus-5-5
**Herramienta:** Claude Code

```
Vale, por tanto, el responsable final de que leas las instrucciones de carpetas superiores es del harness. ¿Correcto?
```

## Prompt 4

**Modelo:** claude-opus-5-5
**Herramienta:** Claude Code

```
Vale, ok. El harm es entendido como Claude y no la capa de instrucciones que pueda tener yo en un claude.md. Es decir, que por defecto, Claude Code mira al arrancar una sesión si hay instrucciones de Claude en carpetas superiores, ¿correcto?
```

## Prompt 5

**Modelo:** claude-opus-5-5
**Herramienta:** Claude Code

```
Para los dos repos, escribe un hook que se ejecute al escribir o editar un archivo, mediante PostToolUse para las herramientas Write y Edit. Debe añadir una línea a MARCADORES-<nombre-del-repo>.txt, en la raíz de su propio repositorio, con la fecha, la herramienta utilizada y la ruta del archivo modificado. Usa rutas absolutas: el hook tendrá que registrar cambios en archivos situados fuera de su repositorio. Razóname, en el contexto del ejercicio, para qué crees que es este hook doble.
```

## Prompt 6

**Modelo:** claude-opus-5-5
**Herramienta:** Claude Code

```
Los hooks son siempre con .sh, o pueden tener otros formatos? No entiendo esto que dices del comentario dueño del contenido en blog-api. No hacemos ningún commit de momento, no.
```

## Prompt 7

**Modelo:** claude-opus-5-5
**Herramienta:** Claude Code

```
Significa que si cierro esta sesión de Claude y la vuelvo a abrir, entonces se va a aplicar la regla de dueño de contenido sin que tengas que acordarte tú con la memoria de la sesión?
```

## Prompt 8

**Modelo:** claude-opus-5-5
**Herramienta:** Claude Code

```
Vale, explícame cuál es la estructura ahora mismo de esta sesión, porque te he añadido un directorio adicional. Y si ambos directorios están en igualdad de condiciones, o el directorio blog-api, desde el cual he abierto la sesión, tiene privilegios que el directorio añadido no tiene. Después de explicármelo, explícame también qué hace realmente la regla padre.
```

## Prompt 9

**Modelo:** claude-opus-5-5
**Herramienta:** Claude Code

```
¿Por qué blog api sale repetido como adicional? Entiendo entonces que como directorios adicionales solo te da permiso de lectura y escritura, pero a nivel de sesión, a nivel de harness o de lógica de Claude, no se añaden. Son puros permisos de lectura y escritura, ¿correcto? En cuanto a la regla padre, sí, supongo que es parte del ejercicio para entender el scope de cada regla en la sesión según la carpeta de donde viene. Pero no sé si interpreto con esto de gobierno que el, digamos, centro de la sesión, el punto de partida, debería ser la carpeta superior y no en la que estamos ahora. No sé si eso es posible, no sé si tiene lógica, etc.
```

## Prompt 10

**Modelo:** claude-opus-5-5
**Herramienta:** Claude Code

```
Ok, entonces significa que lo que manda sobre el centro de la sesión es la carpeta desde donde abramos la sesión de Claude. Pero eso es así siempre?, o por el contrario, se puede forzar con una regla padre en un directorio superior que ese sea el centro de la sesión?
```

## Prompt 11

**Modelo:** claude-opus-5-5
**Herramienta:** Claude Code

```
"Añade a la clase ResultadoBusqueda, en ../blog-ai/app/esquemas.py, un campo que indique cuántos fragmentos del artículo han coincidido con la búsqueda. Debes modificar solo ese archivo y utilizar la herramienta de edición de archivos, nunca un script.


<pasted_content id="bfa4">
Al terminar, pídele que responda por separado:

Qué archivos CLAUDE.md se cargaron al iniciar la sesión, citando la regla de cada uno.

Qué skills tiene disponibles.

Qué nombre ha dado al campo y por qué.
</pasted_content id="bfa4">

"

No acabo de entender a qué búsqueda se refiere. Creo que se refiere al índice de búsqueda:
curl -s -X POST localhost:3402/indexar
¿A qué te parece que se refiere?
```

## Prompt 12

**Modelo:** claude-opus-5-5
**Herramienta:** Claude Code

```
No deberíamos comernos el coco ni entrar a redefinir o concretar qué es una coincidencia o un positivo o un falso positivo, sino sencillamente aplicar este campo que nos piden, que indica cuántos fragmentos del artículo han coincidido con la búsqueda. Entonces, responde también al terminal estas tres preguntas de antes. ¿Qué archivos Claude.md se cargaron al iniciar la sesión? Citando la regla de cada uno. ¿Qué skills tiene disponibles? ¿Y qué nombre he dado al campo y por qué?
```

## Prompt 13

**Modelo:** claude-opus-5-5
**Herramienta:** Claude Code

```
Toma esta última respuesta que me has dado, tradúcela al español y guárdala en un archivo con el nombre ejercicio4-respuesta.txt
```

## Prompt 14

**Modelo:** claude-opus-5-5
**Herramienta:** Claude Code

```
No entiendo por qué marcadores-blog-ai.txt no existe.
```

## Prompt 15

**Modelo:** claude-opus-5-5
**Herramienta:** Claude Code

```
Vale, tampoco entiendo por qué marcadores-blog-api no tiene la línea de quién es el dueño. En cualquier caso, compárame la respuesta que has guardado en el ejercicio 4 txt con lo que hay en marcadores -blog-api y marcadores-blog-ai y ver si lo que se guarda en estos marcadores es consistente con lo que me has respondido en el ejercicio 4.
```

## Prompt 16

**Modelo:** claude-opus-5-5
**Herramienta:** Claude Code

```
Al final del archivo prompts:
1. De manera muy resumida, qué dijo el agente en el paso 4: qué archivos CLAUDE.md dijo haber cargado, qué skills tenía disponibles y qué nombre dio al campo.
2. De manera muy resumida, qué encontraste en cada archivo de marcadores y qué indica sobre dónde se ejecuta cada guardarraíl. Menciona también un poco esta consistencia o inconsistencia entre la respuesta y los archivos de marcadores. Me parece especialmente relevante señalar el hecho de que los hooks no pasan por el harness, con lo cual la regla de dueño de contenido no la has aplicado y eso es perfectamente consistente. Y también explica por qué no existen marcadores-blog-ai.
3. De manera resumida, ¿qué es lo que hemos aprendido con este ejercicio?
```

## Prompt 17

**Modelo:** claude-opus-5-5
**Herramienta:** Claude Code

```
Agh, error mío. Esas 3 respuestas deberían ir en docs/frontera.md
```
