---
name: seedance-storyboard-director
description: "Use whenever a Seedance script and asset bible are approved and the user needs technical storyboard planning, clip segmentation, shot lists, or storyboard sheet prompts/images. Must segment into clips of 15 seconds or less, with 8-9 ideal camera cuts/shots and no more than 10 per clip, before final Seedance prompts."
---

# Seedance Storyboard Director

Transforma el guion aprobado y la biblia de assets en bloques tecnicos para Seedance. Esta etapa decide clips, tomas, timecodes, camara, sonido, transiciones y prompts de storyboard sheet.

## Skill Creator Practices

Esta skill convierte inputs aprobados en un contrato tecnico. No reescribas el guion salvo para resolver continuidad; no escribas prompts Seedance finales salvo como handoff.

## GSTACK Review Lens

Antes de entregar, revisa:

- `CEO`: cada bloque tiene una funcion dramatica clara y no sobra.
- `Design`: hay variedad de plano, angulo y ritmo sin perder continuidad visual.
- `Eng`: cada clip respeta `<=15s`, `<=10` tomas, timecodes sin gaps y assets definidos.
- `DX`: el usuario puede aprobar timing, camara y continuidad de un vistazo.

## Output Location

Si se invoca dentro de un proyecto empaquetado, guarda o prepara storyboards en:

`outputs/<run-id>/03_storyboard/`

Usa nombres por clip:

- `CLIP-01-shot-list.md`
- `CLIP-01-storyboard-prompt.md`
- `CLIP-01-storyboard-tech.png` si se genero imagen.

Actualiza `run_manifest.json` con la lista de clips, duracion, estado aprobado/pendiente y paths relevantes.

## Inputs

Requiere:

- guion puro aprobado.
- Asset Bible aprobada.
- duracion total o duracion objetivo.
- formato; default para storyboard sheets: tabla tecnica vertical tipo guion tecnico/storyboard.
- restricciones de plataforma o de modelo.

## References

- `references/storyboard-output-style.md`: usar siempre antes de generar storyboard sheets finales.
- `references/storyboard-grid-instructions.md`: usar cuando el usuario pida grilla tecnica o tabla visual tipo storyboard.
- `references/storyboard-director-pro-manual.txt`: usar para variedad de planos, continuidad, prompt visual y direccion cinematografica.

## Trigger Examples

- `Con este guion y assets, dividilo en bloques de 15 segundos.`
- `Genera la shot list y storyboard sheets para Seedance.`
- `Necesito el storyboard tecnico antes de los prompts finales.`

## Seedance Constraints

Obligatorio:

- cada bloque `CLIP-##` dura `<= 15s`.
- cada bloque tiene idealmente `8-9` cortes/tomas; maximo estricto `<= 10`.
- no hay gaps en timecodes.
- no asumir memoria entre clips.
- declarar estado inicial/final por bloque.
- si hay continuidad entre clips, reintroducir vestuario, locacion, props, heridas/cambios y posicion inicial.

## Output Contract

Entrega:

1. `Clip Map`: tabla con `CLIP-##`, duracion, objetivo dramatico, locacion, assets requeridos, estado inicial/final.
2. `Shot List`: por clip, con timecode, plano, accion fisica, camara, iluminacion, sonido y transicion.
3. `Storyboard Technical Sheet Prompt`: prompt GPT Image 2 por clip con tabla tecnica.
4. `Storyboard Images`: imagenes generadas o `Pendiente de generacion`.
5. `Continuity Notes`: riesgos o reglas que debe recibir la etapa de Seedance prompts.

## Storyboard Sheet Prompt Pattern

Antes de generar, lee `references/storyboard-output-style.md`. Usa este patron y ajustalo al clip:

`A vertical A4 technical storyboard sheet for CLIP-##, portrait orientation, clean production table layout, [N] rows where N equals the shot count, ideal 8 or 9 rows and never more than 10. Columns must be: No., Illustration, Timecode, Shot, Action, Camera, Sound, Transition. The Illustration column is wide and contains black-and-white storyboard drawings; all other columns contain concise Spanish production notes. Use the approved assets exactly: [asset IDs and concise descriptions]. Professional cinematic storyboard, thin table grid, readable hierarchy, grayscale pencil/ink, no extra panels, no decorative cover, no moodboard.`

Si el usuario comparte una referencia con 16 filas, tratala como referencia de estructura visual, no como cantidad objetivo. El handoff final a Seedance debe respetar `<=10` tomas por bloque.

## Interactive Behavior

Default: frenar al final y pedir aprobacion de bloques/storyboard.

Pregunta:

`Aprobamos estos bloques y storyboards para generar los prompts Seedance o ajustamos timing, tomas, camara o continuidad?`

One-shot: marca `Storyboard aprobado por supuesto operativo` y entrega `Next handoff` para `$seedance-prompt-pack-director`.

## Handoff To Prompt Pack

Incluye:

- Clip Map.
- Shot List completo.
- storyboard image/prompt de cada clip.
- assets requeridos por clip.
- reference mapping sugerido.
- notas de continuidad y negativos visuales.
