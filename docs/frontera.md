1.- Qué dijo el agente: qué CLAUDE.md dijo haber cargado, qué skills tenía y qué nombre dio al campo.

No se cargó ningún CLAUDE.md de blog-ai. No sé si existe porque no lo he buscado.

2. Skills disponibles

- Del proyecto: marcadorblog-api (del repo blog-api) y marcadorblog-ai (del repo blog-ai).
- Artifacts y visualización: artifact-design, artifact-diagramming, artifact-capabilities, dataviz.
- Configuración de Claude Code: update-config, keybindings-help, fewer-permission-prompts, claude-approvals, plugin-authoring, init.
- Revisión y flujo de código: code-review, simplify, security-review, ship-local (/ship), steward, run. /ship y steward solo los puedes iniciar tú.
- Tareas programadas: loop, schedule.
- Referencia: claude-api.
- anthropic-skills: built-in-browser, chrome-browser, computer-use, deep-research, docs, docx, google-workspace, import-memory, morning, pdf, pptx, skill-creator, xlsx.
- Atlassian: assess-release, atlassian-design, before-you-start, catch-up, decision-trace, dependency-map, how-it-works, organize-space, spec-to-backlog, teamwork-graph-context, whos-the-expert.

3. Nombre del campo y por qué

Lo llamé fragmentos_coincidentes:
- Coherencia con el archivo: el resto de nombres usa el mismo vocabulario en español y snake_case (fragmento, fragmentos, fragmentos_indexados).
- Sin confusiones: no se puede confundir con fragmento, que es el texto del mejor fragmento, ni con fragmentos_indexados, que es el total del índice. "Coincidentes" deja claro que cuenta solo los que encajaron con la búsqueda.
- Contrato estable: el campo forma parte del contrato público con blog-api, así que preferí un nombre claro que no haya que renombrar después. Renombrarlo rompería el contrato.

REGLA-PADRE aplicada: gobierno desde fuera de todos los repositorios.

2.- Qué había en cada archivo de marcadores y qué indica sobre dónde se ejecuta cada guardarraíl.

carlo@CLOV10:~/proyectos/blog$ cat blog-api/MARCADORES-blog-api.txt
2026-11-29T23:46:30     Edit    /home/carlo/proyectos/blog/blog-ai/app/esquemas.py
carlo@CLOV10:~/proyectos/blog$ cat blog-ai/MARCADORES-blog-ai.txt
cat: blog-ai/MARCADORES-blog-ai.txt: No such file or directory
