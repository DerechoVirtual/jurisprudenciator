---
name: ordenanzas-municipales
description: Busca y lee en Jurisprudenciator las ordenanzas y los reglamentos de los ayuntamientos españoles. Úsala cuando la cuestión dependa de la norma de un municipio: terrazas y ocupación de vía pública, ruido y horarios, zonas de bajas emisiones y movilidad, viviendas de uso turístico, licencias de obra o de actividad, residuos, animales, venta ambulante, o tributos municipales como el IBI, el ICIO, las tasas y la plusvalía; y al recurrir una multa o una liquidación de un ayuntamiento.
---

# Ordenanzas municipales

## Pasos

1. **`buscar_ordenanzas`** con el municipio y la materia en lenguaje llano. Si el municipio no
   está cubierto, la herramienta lo dice en una sola llamada: no reintentes con variantes.
2. **Elige** la ordenanza vigente: descarta anuncios de exposición pública, padrones y textos
   derogados; si hay texto consolidado y modificación posterior, toma los dos.
3. **`leer_ordenanza`** y localiza el artículo que regula la cuestión (infracción, tipo de
   gravamen, requisito de la licencia, distancia, horario).
4. **Completa con la norma superior** cuando la ordenanza la desarrolla: `buscar_articulo` (por
   ejemplo `TRLRHL` para tributos locales, `LPAC` para el procedimiento) y, para viviendas de uso
   turístico, `consultar_normativa_vivienda_turismo`.
5. **Entrega:** nombre de la ordenanza, boletín y fecha de publicación, el artículo citado
   literalmente y el enlace oficial. En un recurso, añade el plazo y el órgano ante el que se
   recurre.

**Hecho cuando:** el artículo citado procede del texto abierto en esta conversación y consta su
boletín y su fecha.

## Reglas

- Si la herramienta dice que no encuentra la materia en ese municipio, dilo así y remite a la
  sede electrónica del ayuntamiento; no apliques por analogía la ordenanza de otro municipio.
- Una ordenanza puede haberse anulado en parte por sentencia: en asuntos de entidad, comprueba
  con `buscar_sentencias` (`jurisdiccion="CONTENCIOSO"`, `base="AN"` y la provincia).
- Sin conector (no aparecen las herramientas o `estado` falla): dilo e indica
  https://jurisprudenciator.com/instalacion.
