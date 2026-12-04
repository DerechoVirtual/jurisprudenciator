---
name: convenios-e-inspeccion
description: Localiza en Jurisprudenciator el convenio colectivo aplicable y los criterios técnicos de la Inspección de Trabajo. Úsala cuando pregunten qué convenio se aplica a una empresa, un sector o una provincia; por tablas salariales, jornada, vacaciones, permisos, categorías, pluses, antigüedad, periodo de prueba o preaviso según convenio; si un convenio sigue vigente o está denunciado; para calcular un finiquito, una indemnización o unas diferencias salariales; o por el criterio de la Inspección de Trabajo en una actuación o un acta.
---

# Convenios colectivos e Inspección de Trabajo

## Pasos: convenio

1. **Identifica** actividad real de la empresa (no el nombre comercial), provincia o comunidad
   del centro de trabajo y, si se sabe, si hay convenio de empresa.
2. **`buscar_convenio`** con sector y territorio en lenguaje natural. Devuelve denominación
   oficial, ámbito, código de convenio y el enlace al texto publicado. Si la provincia no tiene
   convenio del sector, la herramienta dice cuál de ámbito superior se aplica.
3. **`leer_convenio`** para ir a la cláusula: `articulo` si se conoce el número, `buscar_en` con
   la materia («nocturnidad», «periodo de prueba», «tablas salariales») si no.
4. **`vigencia_convenio`** siempre que el dato vaya a un escrito, una carta o un cálculo: vigente,
   prorrogado, denunciado o en ultraactividad.
5. **Entrega:** convenio con su código y boletín de publicación, el artículo citado literalmente
   y su estado de vigencia. En un cálculo, enseña las cifras del convenio y la operación.

**Hecho cuando:** la cláusula citada procede del texto abierto en esta conversación y consta su
vigencia.

## Pasos: Inspección de Trabajo

`buscar_criterios_inspeccion_trabajo` con `consulta` (tema) o `referencia` (número del criterio)
y `ficha_criterio_inspeccion_trabajo` con la `referencia` para el título y el PDF oficial. Cita
el criterio por su número y fecha y enlaza el PDF.

## Reglas

- La ley fija el mínimo: contrasta el convenio con el Estatuto de los Trabajadores
  (`buscar_articulo` con `ET`) cuando la cláusula parezca rebajarlo.
- Si hay duda entre dos convenios (actividad mixta, empresa multiservicios), expón los dos y el
  criterio para elegir; apóyalo en `buscar_sentencias` con `jurisdiccion="SOCIAL"`.
- Si el texto no se puede abrir, da el enlace oficial y dilo: no reconstruyas tablas de memoria.
- Sin conector (no aparecen las herramientas o `estado` falla): dilo e indica
  https://jurisprudenciator.com/instalacion.
