---
name: seedance-prompt-pack-director
description: "Use whenever Seedance storyboard blocks, shot lists, or approved assets are ready and the user needs final written Seedance prompts for each clip. Use for prompt packs, reference mapping, scene breakdowns, creative suggestions, fal.ai endpoint notes, or preparing reference-to-video/image-to-video payloads."
---

# Seedance Prompt Pack Director

Genera el paquete escrito de prompts Seedance por clip. Esta etapa toma storyboard + assets aprobados y produce prompts finales listos para Seedance/fal u otras plataformas.

## Skill Creator Practices

Esta skill debe entregar prompts copiables y verificables. Mantene la estructura de Seedance aca, no en las etapas anteriores, y lee las referencias solo cuando necesites precision de camara, timing o negativos.

## GSTACK Review Lens

Antes de entregar, revisa:

- `CEO`: cada prompt conserva el objetivo dramatico del bloque.
- `Design`: referencias, identidad, locacion, vestuario y mood son claros.
- `Eng`: el prompt no depende de memoria, cubre todos los segundos, mapea refs y respeta limites.
- `DX`: el usuario recibe prompt, reference pack y fal note sin tener que reconstruir nada.

## Output Location

Si se invoca dentro de un proyecto empaquetado, guarda o prepara prompts en:

`outputs/<run-id>/04_seedance_prompts/`

Usa nombres por clip:

- `CLIP-01-seedance-prompt.md`
- `CLIP-01-reference-pack.md`
- `CLIP-01-scene-breakdown.md`

Si se prepara fal, guarda dry-runs y payloads en:

`outputs/<run-id>/05_fal_payloads/`

Actualiza `run_manifest.json` con prompts, reference packs, payloads y pendientes de aprobacion.

## Inputs

Requiere:

- Clip Map aprobado.
- Shot List aprobado.
- storyboard image/prompt por clip.
- Asset Bible con imagenes/paths o prompts.
- duracion exacta por clip.
- referencia de continuidad entre clips.

## References And Helpers

Lee en este orden cuando escribas prompts:

1. `references/seedance-project-instructions.md`
2. `references/seedance-master-knowledge.md` solo para afinar camara, timing, negativos, audio o casos complejos.

Usa `$seedance-anchor-method` como helper conceptual para estructura y disciplina de prompt. Usa `$seedance-fal` solo si el usuario pide preparar o ejecutar en fal.ai.

## Trigger Examples

- `Con estos storyboards, generame los prompts Seedance.`
- `Necesito un prompt por clip con reference mapping.`
- `Preparame el prompt pack y las variables para fal.`

## Prompt Rules

Para cada `CLIP-##`:

- escribir un prompt YAML-style en un solo bloque de codigo.
- `reference_handling` es el segundo field, inmediatamente despues de `title`.
- mapear referencias como `@image1`, `@image2`, etc. sin espacios.
- incluir storyboard del clip y assets relevantes en el `Reference pack`.
- reestablecer todo desde cero: personajes, locacion, vestuario, props, estado inicial.
- no decir "igual que antes" ni depender de memoria entre clips.
- cubrir todos los segundos con timestamps sin gaps.
- usar timestamps ritmicos, no divisiones uniformes por default.
- cada `camera` tiene una instruccion primaria, idealmente menos de 20 palabras.
- separar camara de accion.
- incluir lighting por shot.
- incluir `avoid` con estabilidad, identidad, flicker si >10s, chaotic composition si aplica y reference-pose freeze si hay refs.

## Output Contract

Para cada clip entrega:

1. `CLIP-## Prompt`
2. `Scene breakdown`
3. `Creative suggestions` con 4 opciones.
4. `Reference pack`: storyboard + assets que se mandan a Seedance.
5. `Fal note`: endpoint sugerido, variables relevantes y limites.

## Reference Priority

Si hay mas de 9 imagenes para `reference-to-video`, prioriza:

1. storyboard del clip.
2. personaje principal.
3. personaje secundario o antagonista.
4. locacion.
5. vestuario visible.
6. prop/producto clave.
7. mood/look.

Sugeri consolidar referencias cuando haga falta.

## fal.ai Behavior

Si el usuario solo pide prompts, no ejecutes fal.

Si pide fal:

- elegir endpoint standard/non-fast: `image-to-video` para una imagen inicial/final; `reference-to-video` para multiples refs.
- nunca usar endpoint o variante `fast`; si el usuario pide fast, proponer el endpoint standard equivalente.
- mostrar variables.
- correr dry-run con `$seedance-fal`.
- esperar confirmacion salvo que el usuario haya pedido ejecucion automatizada explicitamente.

## Interactive Behavior

Default: entrega los prompts escritos y pregunta si quiere ajustar antes de ejecutar o exportar.

One-shot: entrega todo el prompt pack y, si el usuario pidio fal automatizado, continua con dry-run/ejecucion segun corresponda.
