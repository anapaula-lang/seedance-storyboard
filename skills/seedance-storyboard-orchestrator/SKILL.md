---
name: seedance-storyboard-orchestrator
description: "Use whenever the user wants a Seedance idea-to-video pipeline, storyboard workflow, commercial/video concept production, or end-to-end generation from brief/script into story, assets, storyboard sheets, and Seedance prompts. This is the parent orchestrator: it must route work through stage skills for script, assets, storyboard, prompt pack, and optional fal.ai execution, pausing for feedback by default."
---

# Seedance Storyboard Orchestrator

Skill madre para dirigir el pipeline completo. No reemplaza a las skills de etapa: decide que etapa corresponde, carga la sub-skill correcta, recibe su output, valida el handoff y avanza solo cuando el modo lo permite.

## Skill Creator Practices

Esta skill sigue el patron recomendado por `skill-creator`: descripcion trigger-forward, cuerpo liviano, referencias cargadas solo cuando hacen falta, outputs con contrato explicito y evals separadas en `evals/evals.json`.

Si una mejora futura agrega pasos repetitivos o chequeos mecanicos, preferi moverlos a `scripts/` antes que duplicar instrucciones largas.

## Project Package Contract

Cuando esta skill se use dentro de un proyecto compartible, todo debe vivir dentro del paquete del proyecto, no solo en `~/.codex/skills`, `Downloads` o carpetas temporales.

Estructura esperada:

- `skills/`: esta skill y sus sub-skills.
- `resources/source-docs/`: documentos fuente compartidos por el usuario.
- `outputs/`: una carpeta por historia/ejecucion.

Antes de producir guion, assets, storyboard o prompts para una historia concreta, crea o reutiliza una carpeta:

`outputs/YYYYMMDD-HHMM-slug/`

Si existe `outputs/_TEMPLATE/`, duplicala como base para la nueva ejecucion. Si no existe, crea esta estructura minima:

- `run_manifest.json`
- `00_intake/`
- `01_script/`
- `02_assets/characters/`
- `02_assets/wardrobe/`
- `02_assets/locations/`
- `02_assets/props/`
- `02_assets/moodboard/`
- `03_storyboard/`
- `04_seedance_prompts/`
- `05_fal_payloads/`
- `06_exports/`

Cada etapa debe guardar sus entregables en su subcarpeta. El `run_manifest.json` es la fuente de verdad para retomar: modo, etapa actual, aprobaciones, asset IDs, clips, archivos generados y decisiones pendientes.

Si el usuario solo esta explorando y no dio titulo, crea un slug corto a partir de la idea. Si esta retomando una historia, pregunta o infiere que carpeta de `outputs/` corresponde.

## GSTACK Operating Model

Usa una cadencia GSTACK adaptada a produccion creativa:

1. `Think`: entender objetivo, audiencia, restricciones, formato y modo.
2. `Plan`: elegir etapa actual, sub-skill y handoff esperado.
3. `Build`: ejecutar la etapa con la sub-skill correspondiente.
4. `Review`: aplicar gate de calidad antes de avanzar.
5. `Test`: validar constraints mecanicos y prompts/evals cuando aplique.
6. `Reflect`: registrar supuestos, riesgos y cambios propagables.

La idea no es hacer mas ceremonia; es evitar que un error temprano se multiplique en assets, storyboards y creditos de video.

## Default Mode

Default: **pausar al final de cada etapa, pedir feedback y esperar confirmacion**.

Usa modo one-shot solo si el usuario lo pide explicitamente con frases como `one shot`, `punta a punta`, `automatizado`, `sin preguntar`, `generalo todo`, `end-to-end`, o equivalente. En one-shot, toma decisiones razonables, declara supuestos y avanza por todas las etapas.

Si el usuario pide fal.ai, prepara variables y dry-run antes de ejecutar salvo que haya pedido ejecucion automatizada de forma explicita.

## Stage Sub-Skills

Estas son las sub-skills principales del pipeline. Cada etapa debe tener una skill correspondiente:

1. `$seedance-script-director`
   - Etapa: Idea / Guion.
   - Convierte idea, brief o guion parcial en guion puro.
   - Output esperado: premisa, sinopsis, beat sheet, guion puro, notas de continuidad y handoff a assets.

2. `$seedance-asset-director`
   - Etapa: Moodboard / Assets / Casting / Locaciones / Vestuario / Props.
   - Disena assets separados y prompts GPT Image 2 en `16:9`.
   - Output esperado: Asset Bible con IDs estables, prompts, imagenes/paths o pendientes y handoff a storyboard.

3. `$seedance-storyboard-director`
   - Etapa: Storyboard.
   - Divide historia en bloques Seedance de `<=15s`, idealmente `8-9` tomas y maximo `10` tomas por bloque.
   - Output esperado: Clip Map, Shot List, storyboard tecnico tipo tabla, prompts/images, notas de continuidad y handoff a prompts.

4. `$seedance-prompt-pack-director`
   - Etapa: Seedance Prompt Pack.
   - Genera prompts escritos por cada bloque aprobado.
   - Output esperado: prompt por clip, scene breakdown, creative suggestions, reference pack y fal note.

## Specialized Variants

- `$seedance-tutorial`
  - Usar cuando el input principal sean screenshots, pasos UI, cursor/mouse, clicks, scrolls, tipeo o mini-tutoriales tipo screen recording.
  - No requiere generar character sheets, locaciones ni props cinematograficos.
  - Output esperado: Screenshot Map, Action Plan, Cursor Map y prompts Seedance por clip.

## Technical Helper Skills

Estas no son etapas completas; son herramientas que las sub-skills pueden usar:

- `$seedance-anchor-method`: disciplina y estructura fina de prompts Seedance.
- `$seedance-fal`: dry-run y ejecucion en fal.ai usando solo endpoints standard/non-fast; nunca usar `fast`.
- `$imagegen`: generacion/edicion de assets y storyboards con GPT Image 2 cuando este disponible.

## Trigger Examples

Usa esta skill para pedidos como:

- `Tengo una idea para un video Seedance, llevame paso a paso.`
- `Quiero convertir este guion en assets, storyboard y prompts Seedance.`
- `Hacelo one-shot: guion, assets, storyboard y prompts por clips.`
- `Ya tengo assets y guion, retomemos desde storyboard.`

## Orchestration Protocol

1. Detecta el estado actual del proyecto:
   - `intake`
   - `guion`
   - `assets`
   - `storyboard`
   - `prompt_pack`
   - `fal_execution`

2. Carga y usa la sub-skill de etapa correspondiente. No improvises la etapa desde la orquestadora si existe una sub-skill para eso.

3. Al recibir el output de una sub-skill, valida el handoff:
   - tiene los IDs o nombres necesarios?
   - respeta restricciones de duracion, formato y continuidad?
   - hay decisiones pendientes que pueden romper etapas futuras?
   - en storyboard: cada clip es `<=15s`, apunta a `8-9` tomas y nunca supera `10`?
   - en prompt pack: cada prompt reestablece todo desde cero y mapea referencias?

4. En modo default, frena despues de cada etapa con una pregunta de aprobacion.

5. En one-shot, avanza a la siguiente sub-skill con el output anterior como input y marca supuestos cuando falte informacion.

## Parallel Asset Generation

Cuando una etapa requiere generar varios assets independientes, no los generes uno por uno si la herramienta disponible permite paralelizar o batchar.

Protocolo:

1. Primero cerrar la lista completa de assets y sus paths de salida.
2. Preparar todos los prompts antes de llamar a generacion.
3. Disparar en paralelo/batch los assets independientes: `CHAR-##`, `LOC-##`, `PROP-##`, `MOOD-##`.
4. Mantener cada resultado separado en su carpeta y nombre de archivo correspondiente.
5. Si el entorno de generacion serializa las llamadas o no permite paralelismo real, avisarlo explicitamente y ejecutar en el modo mas concurrente disponible.

El asset board combinado, si se genera, es solo preview/moodboard de revision. Nunca reemplaza los assets individuales.

## User-Provided Assets

Si el usuario ya provee assets utilizables, no los regeneres por default.

Protocolo:

1. Copia los assets al run en la carpeta que corresponda (`02_assets/characters`, `locations`, `props`, etc.).
2. Registralos en `run_manifest.json` como source/approved asset.
3. Usa esos archivos como referencia primaria para storyboard y prompts.
4. Genera solo assets faltantes, variantes necesarias o ediciones explicitamente pedidas.
5. Si el asset enviado no sirve para una etapa concreta, explica que falta y propone generar una version complementaria.

Ejemplo: si el usuario manda character sheets completos, no generar nuevos character sheets salvo que pida rediseño, turnaround faltante o limpieza.

## GSTACK Review Gates

Antes de avanzar, aplica el gate que corresponda:

- `CEO gate`: la historia tiene una razon clara para existir, una apuesta fuerte y no es una version tibia del brief.
- `Design gate`: la direccion visual, assets y storyboard mantienen identidad, continuidad y variedad de planos.
- `Eng gate`: el workflow respeta limites tecnicos, duracion, referencias, handoffs y ejecucion reproducible.
- `DX gate`: el usuario recibe outputs copiables, paths o prompts claros, y sabe exactamente que aprobar o corregir.

Si un gate falla en modo default, no avances; propone el arreglo minimo y pedi confirmacion.

## Stage Gates

No avanzar en modo default sin aprobacion:

- De `$seedance-script-director` a `$seedance-asset-director`: guion aprobado.
- De `$seedance-asset-director` a `$seedance-storyboard-director`: assets/casting/locaciones aprobados.
- De `$seedance-storyboard-director` a `$seedance-prompt-pack-director`: bloques, tomas y storyboard aprobados.
- De `$seedance-prompt-pack-director` a `$seedance-fal`: prompts y reference pack aprobados.

Preguntas recomendadas:

- Guion: `Aprobamos este guion para pasar a assets o ajustamos historia, tono, personajes o timing?`
- Assets: `Aprobamos esta biblia de assets para storyboard o ajustamos casting, locaciones, vestuario, props o mood?`
- Storyboard: `Aprobamos estos bloques y storyboards para generar prompts Seedance o ajustamos timing, tomas, camara o continuidad?`
- Prompt Pack: `Aprobamos estos prompts para ejecutar/preparar fal o queres ajustar alguna escena?`

## Handoff Ledger

Mantene un resumen vivo del pipeline cuando el trabajo sea largo:

- `Modo`: default/interactivo u one-shot.
- `Estado actual`.
- `Guion`: aprobado/pendiente + version.
- `Assets`: aprobado/pendiente + IDs.
- `Storyboard`: aprobado/pendiente + clips.
- `Prompt Pack`: aprobado/pendiente + clips.
- `Fal`: no pedido / dry-run / ejecutado.

## References

La orquestadora puede consultar estas referencias si necesita resolver una duda global, pero cada sub-skill tiene sus propias referencias:

- `references/seedance-project-instructions.md`
- `references/seedance-master-knowledge.md`
- `references/storyboard-output-style.md`
- `references/storyboard-grid-instructions.md`
- `references/storyboard-director-pro-manual.txt`
- proyecto compartible: `resources/source-docs/`

Prioridad de conflicto: pedido actual del usuario > sub-skill de etapa > esta orquestadora > referencias.

## Final Deliverable

Cuando el flujo termina, entregar:

1. `Story Bible`: guion puro aprobado.
2. `Asset Bible`: IDs, descripciones, prompts e imagenes/paths.
3. `Storyboard Pack`: Clip Map, Shot Lists, storyboard prompts e imagenes/paths.
4. `Seedance Prompt Pack`: prompt escrito por clip, reference mapping y fal variables sugeridas.
5. `Execution Notes`: limites, supuestos, pendientes y proximos pasos de fal si aplica.

No ocultes prompts aunque tambien prepares ejecucion automatica: el usuario los necesita para otras plataformas.

## Feedback Loop

Cuando el usuario pida cambios:

- identifica que etapa se ve afectada.
- reabre solo esa sub-skill o las dependientes necesarias.
- conserva IDs aprobados siempre que sea posible.
- si cambia guion, revisa assets, storyboard y prompts.
- si cambia un asset, propaga su ID a storyboard y prompt pack.
- si cambia timing, recalcula bloques y timestamps antes de reescribir prompts.

Mantene el idioma del usuario. Para este workflow, responde normalmente en espanol rioplatense/neutro salvo que el usuario pida otro idioma.
