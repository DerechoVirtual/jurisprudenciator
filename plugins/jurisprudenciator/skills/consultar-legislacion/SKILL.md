---
name: consultar-legislacion
description: Trae de Jurisprudenciator el texto vigente y literal de artículos de leyes españolas y normas de la Unión Europea, y localiza normas por materia. Úsala cuando pregunten qué dice un artículo («art. 1124 CC», «394 LEC», «56 del Estatuto», «17 RGPD»), cuando haya que citar o transcribir un precepto, cuando pregunten si una norma sigue vigente o cuándo se reformó, qué ley regula una materia, o la redacción de la normativa de vivienda y turismo en una fecha concreta.
---

# Consultar legislación vigente

Los artículos cambian. El número y la redacción que recuerdes se comprueban siempre antes de
escribirlos.

## Pasos

1. **Artículo concreto:** `buscar_articulo` con `ley` (sigla o nombre: `CC`, `LEC`, `LECrim`,
   `CP`, `ET`, `LRJS`, `LJCA`, `LPAC`, `LGT`, `LIVA`, `LIRPF`, `LAU`, `LPH`, `LSC`, `TRLGDCU`,
   `RGPD`, `Directiva 93/13/CEE`…) y `articulo` (con su apartado o letra si lo hay: `250.1.2`,
   `588 bis a`). Devuelve la redacción vigente y la norma que se la dio.
2. **No sabes la norma o el artículo:** `buscar_boe` por materia (para normas de la UE, dilo en
   la consulta: «directiva…», «reglamento europeo…») y `leer_boe` para abrir la que corresponda.
3. **Vivienda y turismo en una fecha:** `consultar_normativa_vivienda_turismo` con `norma`,
   `articulo` y `fecha` (AAAA-MM-DD) devuelve la redacción aplicable ese día.
4. **Hechos anteriores a una reforma:** di qué redacción es la vigente y cuál regía en la fecha
   de los hechos; si la herramienta no da la anterior, dilo en vez de reconstruirla.
5. **Entrega** el texto entre comillas, con la norma completa (rango, número y fecha), el
   artículo y la reforma que le dio su redacción actual. Explica después, aparte, qué significa.

**Hecho cuando:** cada precepto transcrito procede de una respuesta de la herramienta en esta
conversación.

## Reglas

- Si `buscar_articulo` no encuentra el precepto, prueba una vez con el nombre completo de la ley
  y otra con `buscar_boe`; si sigue sin aparecer, dilo y no lo transcribas de memoria.
- Legislación autonómica: Jurisprudenciator cubre la estatal y la de la UE; para la autonómica,
  acude al boletín oficial de la comunidad y cítalo con enlace y fecha de consulta.
- Sin conector (no aparecen las herramientas o `estado` falla): dilo, indica
  https://jurisprudenciator.com/instalacion y no cites artículos de memoria.
- La legislación se atribuye al BOE consolidado (o al Diario Oficial de la UE).
