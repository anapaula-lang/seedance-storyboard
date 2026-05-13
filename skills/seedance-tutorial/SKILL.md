---
name: seedance-tutorial
description: "Use when the user wants to turn screenshots, screen captures, UI steps, platform walkthroughs, product demos, mini-tutorials, how-to scripts, mouse/cursor movement, typing, clicks, scrolls, or screen-recording-style videos into Seedance-ready prompts. This is the Seed Dance Tutorial sub-skill."
---

# Seed Dance Tutorial

Convierte screenshots de una o varias plataformas y un paso a paso narrado en prompts Seedance para videos que parezcan una captura de pantalla real: cursor moviendose, clicks, scrolls, tipeo, zooms sutiles y continuidad UI.

## When To Use

Usa esta skill para:

- mini-tutoriales de software o plataformas.
- screen-recording-style videos con mouse/cursor visible.
- demos donde el usuario provee screenshots y una lista de acciones.
- flujos con varias apps, tabs, Finder, navegadores, Claude Code, dashboards o herramientas web.
- prompt packs Seedance para tutoriales con voz en off.

No uses el pipeline cinematografico completo de guion-assets-storyboard salvo que el usuario pida personajes, locaciones o escenas filmicas. Aca los assets principales son screenshots y estados UI.

## Output Location

Si se invoca dentro de un paquete compartible, guarda todo en:

`outputs/<run-id>/`

Estructura recomendada:

- `00_intake/`: brief, voz en off original, screenshots de referencia.
- `02_assets/screenshots/`: screenshots aprobados si el run necesita duplicarlos fuera del intake.
- `03_action_plan/`: mapa de pasos, cursor map, clip map.
- `04_seedance_prompts/`: prompts finales por clip y reference packs.
- `05_fal_payloads/`: dry-runs o payloads si se prepara fal.
- `06_exports/`: pack final.

Actualiza `run_manifest.json` con screenshots, clips, prompts y pendientes.

## Inputs

Recolecta o infiere:

- screenshots con orden y rol.
- paso a paso de acciones UI.
- voz en off o texto tutorial.
- formato final: default `16:9`.
- duracion objetivo: default bloques de `<=15s`.
- si hay que simular una sola grabacion continua o varios cortes limpios.

Si el usuario ya mando screenshots, no los recrees. Copialos al run, asignales IDs `SCREEN-##` y usalos como referencias primarias.

## References

Lee cuando haga falta:

1. `references/tutorial-prompting.md`: reglas especificas de cursor, clicks, UI, voiceover y continuidad.
2. `references/seedance-project-instructions.md`: estructura base del Seedance Prompter.
3. `references/seedance-master-knowledge.md`: afinar timing, camara, negativos y reference handling.

## Workflow

1. `Intake`: copiar screenshots, mapear `SCREEN-##`, registrar plataformas y estado visible.
2. `Action Plan`: convertir el paso a paso en acciones atomicas: move, click, wait, copy, paste, type, scroll, open, switch app.
3. `Clip Map`: agrupar acciones en clips `<=15s`; ideal 4-7 acciones UI por clip.
4. `Cursor Map`: para cada clip declarar punto inicial, recorrido, clicks, hover, scroll, focus y estado final.
5. `Prompt Pack`: escribir un prompt Seedance por clip, con referencias y timestamps.
6. `Review Gate`: validar que los screenshots no se deformen, que el mouse sea visible y que los textos importantes queden legibles.

Default: si el usuario no pide one-shot, frenar despues del Action Plan y pedir aprobacion. Si pide probar, generar, automatizar o avanzar, crear el prompt pack sin detenerse.

## Prompt Rules

Cada prompt debe:

- reestablecer desde cero la pantalla inicial del clip.
- mapear referencias como `@image1`, `@image2`, etc.
- pedir estilo `real screen recording`, no cinematic UI fantasy.
- mantener UI flat, sharp, readable y estable.
- incluir cursor blanco o negro con sombra sutil.
- describir movimiento de cursor con intencion humana: pausas, hover, micro-correcciones.
- incluir clicks visibles con ripple pequeño o highlight sutil.
- incluir typing/paste solo cuando corresponde y sin inventar texto sensible.
- usar zoom/crop muy sutil si ayuda a leer, pero no convertirlo en motion graphics.
- cubrir el clip con timestamps sin gaps.
- incluir `avoid`: warped UI, unreadable text, fake browser chrome, hallucinated buttons, cursor teleporting, excessive camera shake, hand-held camera look.

## Screenshot Preflight

Antes de ejecutar Seedance:

- crear variantes exactas del aspect ratio final, default `16:9`.
- para 1080p horizontal, preparar screenshots `1920x1080` con crop/scale deterministico.
- evitar mandar capturas con aspect ratio cercano pero no exacto, porque pueden generar margenes o letterboxing.
- si se usa GPT Image 2 para pulir una UI, tratarla como rama experimental: puede limpiar ruido, pero tambien puede inventar iconos, logos o texto.
- default para UI/screenshots reales: usar crop/scale/sharpen deterministico como fuente principal. No usar GPT Image 2 polish como unica fuente de verdad visual.

## A/B Vision Review

Cuando existan dos o mas renders de prueba:

- usar vision/video-use para extraer contact sheets y keyframes comparables.
- registrar que tramos funcionan y que tramos contaminan la UI.
- si un nuevo render reordena pasos o arrastra errores, no venderlo como final: hacer un best-of edit con los mejores segmentos de las variantes aprobables.
- guardar el EDL en `edit/edl-*.json`, contact sheets en `edit/vision_compare/` y el export final en `06_exports/`.
- evitar mandar renders defectuosos como video references a Seedance si sus errores pueden contaminar la siguiente generacion.
- para UI tutoriales, prohibir explicitamente overlays grandes, captions inventados, banners, labels o texto flotante sobre screenshots salvo que el usuario lo pida.

## Pacing

Para tutoriales de 15s, evitar un solo click lento por clip. Default:

- ritmo compacto pero legible.
- 6-10 acciones UI atomicas por clip si son simples.
- clicks, app switches y scrolls pueden convivir en un mismo clip si el cursor guia claramente.
- usar pausas cortas de hover, no pausas largas salvo que haya carga real.

## Fal Execution Rule

Si se prepara o ejecuta Seedance via fal.ai, usar `$seedance-fal` y solo endpoints standard/non-fast.

Nunca usar `fast`, aunque el usuario pida rapidez o aunque fal.ai ofrezca un endpoint fast. Para tutoriales, la fidelidad de UI y 1080p tienen prioridad sobre velocidad.

## Seedance Tutorial Prompt Pattern

Usa este patron por clip:

```text
title: CLIP-## - <nombre>
reference_handling:
  @image1 = SCREEN-##, locked UI source. Preserve layout, typography, colors, browser/app chrome, and visible text as much as possible.

duration: <seconds>
format: 16:9 screen recording tutorial
base_setup:
  A realistic desktop screen recording. The UI is sharp and stable. A visible mouse cursor performs the actions. No physical camera, no cinematic lens, no fake 3D interface.

timeline:
  00:00-00:02 ...
  00:02-00:05 ...

cursor_behavior:
  Start at <location>. Move with human easing. Pause on hover. Click with subtle ripple. Do not teleport.

voiceover_alignment:
  <sentence or beat matched to this clip>

visual_constraints:
  Preserve screenshot fidelity. Keep text readable. Use only subtle pan/zoom when needed.

avoid:
  warped UI, illegible text, invented menus, cursor jumping, random windows, fake app layout, over-stylized motion graphics.
```

## GSTACK Review Lens

- `CEO`: el tutorial hace una promesa clara y avanza sin pasos decorativos.
- `Design`: la UI se ve real, limpia y legible; el cursor guia la atencion.
- `Eng`: cada clip es autocontenido, `<=15s`, referencias mapeadas y sin gaps.
- `DX`: el usuario recibe prompts copiables, reference packs y paths.

## Handoff

Entrega:

1. `Screenshot Map`
2. `Action Plan`
3. `Clip Map`
4. `Cursor Map`
5. `Seedance Prompt` por clip
6. `Reference Pack` por clip
7. `Fal note` si aplica
