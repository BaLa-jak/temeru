# temeru

* **Author:** Yadid Rosell
* **Date:** 2026-12-03

## Overview

temeru es un multiplexor TUI en Rust, de uso personal, que corre dentro de foot (Wayland, Omarchy/Hyprland). Tiene una barra lateral de workspaces (uno por carpeta de proyecto) con el estado de cada agente Claude, paneles de shell y de Claude, un árbol de archivos (abrir, crear, borrar a la papelera) y un panel de editor que se abre y cierra con una tecla y aloja micro. Al cerrar guarda el layout, el cwd, el scrollback de los shells y los IDs de sesión de Claude. Al volver reabre los shells con su texto anterior, reanuda Claude con `--resume` y muestra un resumen sin IA de "dónde lo dejé". No hay daemon. Metas: arranque < 1 s, latencia de tecla ≤ tmux, poca memoria.

Lo que aporta de verdad es pequeño: el estado de los agentes en la barra lateral, el `--resume` automático y el resumen. Casi todo lo demás ya existe en tmux o Zellij.

## Analysis

### Bloqueantes
- **B1 Construir vs. extender.** No está registrado por qué no se usa tmux o Zellij con un compañero fino. Un binario propio obliga a mantener para siempre la emulación VT, el PTY, el input y el render. Hace falta un motivo de rechazo escrito y un spike corto antes de M1.
- **B2 Copiar y pegar.** La selección de foot cruza los bordes de los panes, y el scrollback vive dentro de temeru. Solución mínima: zoom de pane, una tecla "ver historial" que vuelca el texto a un archivo temporal y lo abre en micro, OSC 52 y Shift+arrastrar. No hace falta un modo de copia propio.
- **B3 Fidelidad del input y de la emulación** para claude y micro: teclado kitty (Shift+Enter), bracketed paste, modo 2026, ratón, OSC 8/52, caracteres anchos y resize. `alacritty_terminal` no trae codificador de teclas. Hace falta un spike de go/no-go con un pane de claude.
- **B4 Guardar solo al salir pierde datos.** Cerrar foot manda SIGHUP, y además puede haber panics. Hay que escribir el estado cada vez que cambia (archivo temporal + rename), el scrollback cada 30–60 s y al recibir SIGHUP/SIGTERM, un panic hook y `flock` para que no corran dos instancias.
- **B5 Reanudar todo a la vez rompe la meta de 1 s.** Cada claude es un proceso Node de unos 150–300 MB. Arranque perezoso: solo se levanta el workspace activo. Los panes de Claude dormidos muestran la tarjeta del resumen y lanzan `--resume` al recibir el foco.
- **B6 Hooks.** `~/.claude/settings.json` no se toca, porque ya lo gestiona otra herramienta. Cada pane se lanza con `claude --settings <hooks de temeru>`. El hook `temeru hook <evento>` manda una línea a `$TEMERU_SOCK`, no imprime nada, sale siempre con 0 y tarda < 10 ms.

### Mayores
- **Mapeo pane ↔ sesión:** se lanza con `--session-id <uuid>` y cada `SessionStart` sobrescribe el ID guardado. Nunca adivinar "el JSONL más reciente". Antes de reanudar, comprobar que el transcript existe; si no, lanzar un claude nuevo con aviso.
- **Estados:** trabajando (UserPromptSubmit/PreToolUse), te necesita (Notification), turno terminado (Stop), salió (el PTY se cerró), desconocido (tras restaurar). Esc no emite Stop, así que se combina con la salida del proceso y un timeout sin actividad.
- **El JSONL no es un contrato estable:** parsear con `serde_json::Value`, leer solo la cola del archivo, ignorar sidechains y subagentes, usar `transcript_path` del hook y degradar en silencio. Fuente preferida para el resumen: prompt del hook + `git status`, con el JSONL de respaldo.
- **Scrollback:** guardar texto renderizado con SGR (no bytes crudos), no guardar en alt-screen, no guardar el de los panes de Claude, límite de 3k–10k líneas, archivos 0600 y un marcador "restaurado <fecha>".
- **Sin daemon:** confirmar antes de salir si hay un agente trabajando. Cada hijo con `setsid` y una señal al salir para no dejar huérfanos.
- **Editor:** micro no acepta "abre este archivo" desde fuera, así que se usa un proceso de micro por archivo, apilados y reutilizados.
- **Atajos:** un prefijo único (Ctrl-Space), una forma de enviarlo literal al pane y foco con el ratón.
- **Medición:** arranque = primer frame; RSS de temeru < 50 MB sin contar los hijos; harness PTY con p50/p99 contra tmux.
- **Estado persistido:** `$XDG_STATE_HOME/temeru/state.json` con versión. Si está corrupto, se renombra a `.bak` y se arranca limpio.
- **Frontera:** todo lo específico de Claude vive en `agent::claude`. Si se borra ese módulo, el multiplexor sigue funcionando.

## Goals vs. Non-Goals

* **Objetivos:** estado de los agentes por proyecto; cerrar y volver días después con todo restaurado; resumen sin IA; Claude y micro funcionan igual que en foot; rendimiento medido; `settings.json` intacto.
* **No-objetivos:** procesos que sobreviven a la salida o detach; restaurar el scrollback de Claude; editor propio, modo vim, diffs o resúmenes con IA; ventana propia; modo de copia propio; relanzar dev servers; archivo de configuración y temas (por ahora).

## Alternatives Weighed

- **tmux + compañero fino:** unas 50 líneas, pero sin barra lateral persistente. Sirve como Stage 0 para validar los hooks; `temeru hook` y `temeru summary` se reutilizan.
- **Zellij + plugin WASM:** tiene servidor, más memoria, resucita `claude` sin `--resume <id>` y su API cambia. Descartado salvo que el spike diga otra cosa.
- **Hyprland + script + waybar:** sin panes dentro de una ventana y atado a Hyprland.
- **Crates:** `alacritty_terminal` fijado a una versión exacta (frente a vt100, que no soporta teclado kitty, o wezterm-term, que es pesado); ratatui + crossterm; socket Unix para los hooks (frente a archivos + inotify).

## Key Decisions & Staging

Decisiones tomadas por el autor (2026-12-03):
- **Empezar con la Etapa 0 sobre tmux.** La decisión de construir el binario queda detrás del gate de la Etapa 0 (dos semanas de uso real y una carencia concreta de tmux escrita).
- **Tecla prefijo: Ctrl-Space.**

- **Scrollback: 3 000 líneas por pane de shell.**
- **Detección automática:** cualquier pane que emita `SessionStart` pasa a ser pane de Claude, porque el autor abre `claude` a mano desde el shell. Al salir Claude (el PTY sigue vivo con el shell), el pane vuelve a ser de shell. Al restaurar, un pane con sesión de Claude activa se reabre como shell en su cwd y lanza `claude --resume <id>` dentro de él. Así, al salir de Claude queda el shell, igual que antes de cerrar.
  - Consecuencia: los hooks no pueden ir en `claude --settings` (temeru no lanza Claude). Opciones a verificar en la Etapa 0: exportar en el shell de cada pane un alias/función `claude` que añada `--settings <hooks de temeru>`, o, como último recurso, un hook en `settings.json` que no haga nada si `TEMERU_PANE_ID` no existe (esto rompe la regla de no tocar `settings.json`).

- **Editor: micro**, confirmado por el autor. temeru solo se integra con micro; Microsoft `edit` queda fuera ("Rejected by author: soportar dos editores duplica la integración sin beneficio claro").

### Detalle de la Etapa 0
1. `temeru hook <evento>`: lee el JSON del hook por stdin, manda una línea a `$TEMERU_SOCK` (o en tmux: `tmux set -p @claude_state <estado>`), no imprime nada, sale siempre con 0.
2. `temeru summary <transcript.jsonl>`: lee la cola del archivo y muestra el último prompt, la última respuesta y los archivos tocados (más `git status --porcelain`).
3. Verificar ejecutando `claude`: que los hooks de `--settings` se suman a los globales, `--session-id`, el ID tras `--resume` y tras `/clear`, si Esc emite `Stop`, y los campos reales del payload.
4. Harness de latencia en `bench/`: p50/p99 del eco de teclas en tmux sobre foot.
5. Integración en tmux: el estado se muestra en la status line, con el prefijo en Ctrl-Space.
- **Gate:** tras dos semanas de uso, decidir si se construye el binario (Etapas 1–7).

| Etapa | Alcance | Criterio |
|---|---|---|
| 0 | `temeru hook`, `temeru summary`, verificar flags de claude, medir tmux | flags documentadas, línea base de latencia, gate para decidir si se hace el binario |
| 1 | un pane: alacritty_terminal + ratatui + codificador de teclas | claude, micro y vim correctos; p99 ≤ tmux + 1 ms |
| 2 | splits, prefijo, ratón, pegado, zoom, ver historial, OSC 52 | input aislado por pane |
| 3 | persistencia atómica, SIGHUP, flock, scrollback 0600 | `kill -9` pierde ≤ 30 s |
| 4 | agent::claude: hooks, estados, resume | barra lateral < 200 ms; resume correcto |
| 5 | workspaces + arranque perezoso | < 1 s con 3 workspaces / 8 panes; RSS < 50 MB |
| 6 | resumen | fixtures; 200 MB en < 50 ms |
| 7 | árbol + editor | `.trashinfo`; sin pérdida de cambios |

## Verification
Cada etapa se cierra con su criterio de la tabla. El harness de latencia vive en `bench/`. Hay fixtures de JSONL fijados a la versión de Claude.
