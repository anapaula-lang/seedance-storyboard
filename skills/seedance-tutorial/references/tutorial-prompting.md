# Tutorial Prompting Reference

## Goal

Generar videos que parezcan una grabacion de pantalla real, no una recreacion artistica de una interfaz.

## Screen Fidelity

- El screenshot es el asset principal.
- Preservar layout, colores, tipografia, barra superior, sidebar, botones y textos visibles.
- Evitar que Seedance invente botones o cambie navegacion.
- Si una accion requiere una pantalla que no existe en screenshots, marcarlo como `generated bridge` y mantenerlo breve.

## Cursor Behavior

El cursor es el actor principal.

Buen comportamiento:

- arranca visible.
- se mueve con easing humano, no en linea perfectamente mecanica.
- hace pausas breves antes de clicks.
- usa micro-correcciones naturales.
- click con ripple o highlight sutil.
- scroll suave, con inercia ligera.
- tipeo/paste con caret visible cuando aplica.

Evitar:

- teleporting.
- cursor gigante.
- cursor que tapa texto importante.
- clicks sin consecuencia visual.
- movimientos demasiado rapidos para seguirlos.

## Tutorial Rhythm

Para cada clip de hasta 15s:

- 1 pantalla principal, maximo 2 si hay cambio de app.
- 4-7 acciones UI atomicas.
- una idea de voz en off.
- estado inicial y final claros.

Acciones atomicas validas:

- `move_to`
- `hover`
- `click`
- `double_click`
- `scroll`
- `type`
- `paste`
- `copy`
- `select`
- `open`
- `switch_app`
- `wait`

## Visual Style

Default:

- realistic desktop screen recording.
- clean 16:9 crop.
- subtle pan/zoom only to improve readability.
- no physical camera, no handheld, no depth of field.
- no cinematic UI replacement.
- no animated presenter unless explicitly requested.

Optional overlays:

- small click ripple.
- soft focus ring around target.
- brief translucent label if the user asks for captions.

## Voiceover Alignment

El texto de voz debe dividirse por clip. No meter todo en un solo prompt.

Cada clip debe indicar:

- frase de VO principal.
- accion visual que corresponde.
- pausa si hay que esperar carga o generacion.

## Reference Strategy

Si hay muchas screenshots:

1. screenshot inicial del clip.
2. screenshot final o target screen.
3. plataforma secundaria si hay app switch.
4. logos o brand folder solo si el clip habla de marca.

No mandar screenshots innecesarios a cada clip; confunden al modelo.

## Negatives

Usar estos negativos por defecto:

`warped UI, unreadable text, hallucinated buttons, changed brand logo, fake browser chrome, cursor teleporting, random popups, excessive motion blur, cinematic camera, handheld camera, 3D interface, over-stylized motion graphics, wrong app state, duplicated cursor`
