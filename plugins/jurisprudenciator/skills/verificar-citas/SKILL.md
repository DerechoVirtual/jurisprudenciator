---
name: verificar-citas
description: Comprueba en Jurisprudenciator que las sentencias y los artículos citados en un texto existen y dicen lo que se les atribuye. Úsala cuando pidan revisar o verificar las citas de una demanda, un recurso, un informe o un contrato; cuando pregunten «¿existe esta sentencia?» o den un ECLI, un ROJ o un «STS 123/2020» para comprobar; cuando traigan un texto escrito por otra IA; y siempre antes de dar por terminado un escrito que cite jurisprudencia o legislación.
---

# Verificar las citas de un texto

Revisión de solo lectura: el texto no se modifica hasta que el abogado lo pida.

## Pasos

1. **Inventario.** Lista todas las citas del texto: resoluciones (órgano, fecha, número, ECLI o
   ROJ) y artículos (norma y número). El inventario es exhaustivo: ninguna cita queda fuera.
2. **Legislación:** `verificar_escrito` con el texto completo. Detecta artículos inexistentes o
   derogados, reformas mal atribuidas y contenidos que no casan. Para cada artículo dudoso,
   `buscar_articulo` y compara la redacción vigente con lo que el texto afirma.
3. **Jurisprudencia:** `buscar_por_cita` con cada ECLI o ROJ; también admite «STC 31/2010» o
   «C-311/19». Si la cita solo trae órgano, fecha y número, `buscar_sentencias` con esos datos.
4. **Contenido:** para las resoluciones que sostienen un argumento o llevan comillas,
   `leer_sentencias` con `parrafos=3` y `terminos`, y comprueba que el párrafo citado existe y
   dice eso.
5. **Informe** en tabla, una fila por cita, con uno de estos estados:

   | Estado | Significa |
   |---|---|
   | VERIFICADA | Existe y dice lo que el texto afirma |
   | EXISTE, NO COINCIDE | Existe, pero la fecha, el órgano, el número o el contenido no casan |
   | NO ENCONTRADA | Jurisprudenciator no la localiza: no debe presentarse así |
   | SIN COMPROBAR | No se pudo consultar (cuota, fallo del conector, fuente no cubierta) |

   Debajo, las correcciones propuestas: el dato correcto de cada «no coincide» y, para cada «no
   encontrada», una resolución real que sostenga lo mismo si `buscar_sentencias` la encuentra.

**Hecho cuando:** todas las filas del inventario tienen estado y ninguna se ha marcado
«verificada» sin una respuesta de la herramienta en esta conversación.

## Reglas

- «No encontrada» no es «falsa»: di que no se ha localizado y que no debe citarse sin comprobar.
- Sin conector (no aparecen las herramientas o `estado` falla): dilo, indica
  https://jurisprudenciator.com/instalacion y no valides ninguna cita de memoria.
- No envíes a las herramientas nombres ni datos personales del cliente salvo dentro del texto que
  pasa `verificar_escrito`; si el abogado lo prefiere, anonimízalo antes.
