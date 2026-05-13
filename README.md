# Seedance Storyboard Project

Paquete compartible para producir historias Seedance de punta a punta.

## Estructura

- `skills/`: skill madre y sub-skills por etapa.
- `resources/source-docs/`: documentos fuente originales del proyecto.
- `resources/style-examples/`: ejemplos visuales para character sheets, grids de locacion y storyboards tecnicos.
- `resources/style-examples/tutorial-screenshots/`: ejemplos para mini-tutoriales tipo screen recording.
- `outputs/`: ejecuciones concretas, una carpeta por historia.

## Uso recomendado

Invoca la skill madre:

`$seedance-storyboard-orchestrator`

Por default, el flujo pausa al final de cada etapa para feedback. Si queres automatizar todo, pedi modo `one-shot`.

Para mini-tutoriales con screenshots, cursor, clicks, tipeo y grabacion de pantalla simulada, invoca:

`$seedance-tutorial`

## Contrato de outputs

Cada historia o ejecucion debe guardarse en:

`outputs/YYYYMMDD-HHMM-slug/`

Usa `outputs/_TEMPLATE/` como molde de carpetas. El contrato detallado esta en `OUTPUT_CONTRACT.md`.

## Fal

La key local de Fal vive en `.env.local` para este proyecto y tambien se carga globalmente desde `~/.fal/env`. No incluir `.env.local` al comprimir o compartir el paquete.
