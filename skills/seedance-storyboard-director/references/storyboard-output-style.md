# Storyboard Output Style

Usar siempre para storyboard sheets finales de Seedance.

## Formato Base

- Hoja tecnica tipo storyboard + guion tecnico.
- Preferencia: vertical/portrait, estilo A4 o poster largo.
- Horizontal solo si mantiene columnas claras y lectura de tabla.
- Una imagen por clip, no un asset board general.
- Cada fila representa un corte/toma real del clip.

## Columnas Obligatorias

La tabla debe incluir estas columnas, en este orden:

1. `No.`
2. `Illustration`
3. `Timecode`
4. `Shot`
5. `Action`
6. `Camera`
7. `Sound`
8. `Transition`

## Cantidad De Filas

- Ideal por clip de 15 segundos: `8-9` filas.
- Maximo estricto por clip: `10` filas.
- Referencias de 16 filas sirven solo para estructura visual; no copiar esa cantidad salvo que no sea un clip Seedance final.

## Illustration Column

- La columna `Illustration` debe ser la mas ancha.
- Cada ilustracion debe ser storyboard cinematografico en blanco y negro / grayscale.
- Estilo: lapiz/tinta, line art, sombreado claro, direccion de camara legible.
- Mantener consistencia de personajes, vestuario, locacion y props desde la Asset Bible.

## Technical Notes

- `Timecode`: sin gaps, cubrir todo el clip.
- `Shot`: tipo de plano breve, por ejemplo `Wide Shot`, `Medium Shot`, `Close-up`, `OTS`, `Insert`.
- `Action`: accion fisica concreta, no resumen narrativo abstracto.
- `Camera`: movimiento, lente o composicion.
- `Sound`: SFX, ambiente, musica o silencio.
- `Transition`: `Corte directo`, `Fundido`, `Fade out`, etc.

## Prompt Guardrails

El prompt de imagen debe pedir:

- tabla tecnica, no collage ni moodboard.
- exactamente la cantidad de filas del shot list.
- no filas extra.
- no portada.
- no paneles sueltos sin columnas.
- texto compacto en espanol; aceptar que la imagen pueda simplificar texto, pero la estructura debe ser clara.
