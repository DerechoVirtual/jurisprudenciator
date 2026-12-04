---
name: buscar-jurisprudencia
description: Busca y lee sentencias y autos españoles en Jurisprudenciator y devuelve el párrafo literal con su ECLI. Úsala cuando pidan jurisprudencia, sentencias, doctrina o «qué dicen los tribunales» sobre una cuestión; la línea del Tribunal Supremo; sentencias de una Audiencia Provincial, un TSJ o un juzgado concretos; sentencias del Tribunal Constitucional o del TJUE; sentencias a favor y en contra de una tesis; jurisprudencia para fundamentar una demanda, un recurso o un informe; o un informe de jurisprudencia sobre un tema.
---

# Buscar jurisprudencia

## Pasos

1. **Formula la cuestión jurídica** en lenguaje de sentencia (institución + problema), sin nombres
   de partes. «Retraso desleal en reclamar rentas», no «mi casero me reclama ahora».
2. **`buscar_sentencias`** con `consulta` y los filtros que acotan de verdad:
   - `base`: `"TS"` (Supremo, por defecto), `"AN"` (Audiencia Nacional, TSJ, Audiencias y
     juzgados), `"TC"`, `"TJUE"`.
   - `jurisdiccion` (`CIVIL`, `PENAL`, `CONTENCIOSO`, `SOCIAL`, `MILITAR`), `provincia`,
     `tipo_organo` (`AP`, `TSJ`, `JPI`…), `tipo_resolucion` (`SENTENCIA`/`AUTO`).
   - `fecha_desde`/`fecha_hasta` (dd/mm/aaaa). En materias reformadas, `fecha_desde` posterior a
     la reforma.
   Si la lista sale amplia o desviada, `opciones_busqueda` y otra formulación. Máximo tres
   búsquedas por cuestión antes de decir que no hay resultado claro.
3. **Elige** por órgano, fecha y resumen: primero Pleno o Sala del Supremo, después la más
   reciente que mantiene la doctrina, después la Audiencia del partido judicial del asunto. Buscar
   no consume puntos del plan; leer sí: lee solo las que vas a citar (2-3 por cuestión; en un
   informe, las que el abogado pida).
4. **`leer_sentencias`** con `citas` (ROJ o ECLI copiados tal cual; el ECLI de un auto acaba en
   `A`), `parrafos=3` y `terminos` del punto a acreditar. Si la lectura se corta,
   `continuar_lectura`.
5. **Entrega** por cada resolución: órgano, sala y sección, fecha, número, ECLI, el párrafo
   literal entre comillas y una frase con lo que acredita. Si hay líneas contradictorias, dilo y
   ordénalas por jerarquía y fecha.

**Hecho cuando:** cada resolución citada se ha leído en esta conversación y su párrafo es literal.

## Informe de jurisprudencia

Cuando pidan un informe: tabla con órgano, fecha, ECLI, sentido del fallo y doctrina en una
línea; después, la doctrina dominante con sus párrafos literales, las resoluciones en contra y una
valoración crítica de cómo encaja en el caso. Di cuántas resoluciones se han leído y cuántas solo
constan por su resumen.

## Reglas

- Cita doctrina (fundamentos de Derecho), no el relato de hechos ni los datos personales de las
  partes de aquel pleito.
- Una sentencia que el abogado traiga o que aparezca en internet solo se cita si `buscar_por_cita`
  la localiza y `leer_sentencias` la abre.
- Sin conector (no aparecen las herramientas o `estado` falla): dilo, indica
  https://jurisprudenciator.com/instalacion y no cites sentencias de memoria.
- La fuente se nombra «Jurisprudenciator» o «la base oficial de jurisprudencia».
