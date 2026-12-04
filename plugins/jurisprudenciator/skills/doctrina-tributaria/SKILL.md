---
name: doctrina-tributaria
description: Busca en Jurisprudenciator el criterio de Hacienda y de los tribunales económico-administrativos. Úsala en cualquier cuestión fiscal española: consultas vinculantes de la Dirección General de Tributos, resoluciones del TEAC y de los TEAR, cómo tributa una operación en IVA, IRPF, Sociedades, ITP y AJD, Sucesiones y Donaciones o plusvalía, deducciones y exenciones, recargos y sanciones tributarias, y la preparación de alegaciones, recursos de reposición o reclamaciones económico-administrativas contra la Agencia Tributaria.
---

# Doctrina tributaria

En materia fiscal la respuesta se arma por capas: la ley, el criterio administrativo y la
jurisprudencia. Cada capa sale de su herramienta.

## Pasos

1. **Ley:** `buscar_articulo` con la norma del impuesto (`LIVA`, `LIRPF`, `LIS`, `LGT`, `LISD`,
   `TRLITPAJD`, `TRLRHL`…) y el artículo. Para reglamentos u órdenes, `buscar_boe`.
2. **Criterio de Hacienda:** `buscar_consultas_hacienda` con la operación descrita en términos
   tributarios; `leer_consulta_hacienda` con el número (por ejemplo `V0282-26`) para el texto
   íntegro de las 1-2 más cercanas al caso.
3. **Doctrina económico-administrativa:** `buscar_doctrina_teac`; `leer_resolucion_teac` con el
   número de RG (el número va con cinco dígitos: `00/06291/2024`). Señala si es unificación de
   criterio o doctrina reiterada, porque vincula a la Administración.
4. **Jurisprudencia**, si el criterio está discutido o el asunto va al contencioso:
   `buscar_sentencias` con `jurisdiccion="CONTENCIOSO"` (`base="TS"` para casación; `base="AN"`
   para Audiencia Nacional y TSJ) y `leer_sentencias` de las que se citen.
5. **Entrega:** cómo tributa o qué cabe alegar; después las fuentes por capas, cada una con su
   referencia (artículo, número de consulta y fecha, RG y fecha, ECLI) y su párrafo literal. Si
   las capas se contradicen, dilo y explica cuál prevalece y ante quién.

**Hecho cuando:** cada consulta, resolución o sentencia citada se ha abierto en esta conversación.

## Reglas

- Una consulta de la DGT vincula a la Administración con el consultante y en casos idénticos;
  no vincula a los tribunales. Dilo cuando el criterio perjudique al cliente.
- Tributos cedidos y locales: la normativa autonómica y las ordenanzas fiscales cambian la
  respuesta; para las municipales, `buscar_ordenanzas`.
- Sin conector (no aparecen las herramientas o `estado` falla): dilo, indica
  https://jurisprudenciator.com/instalacion y no cites consultas ni resoluciones de memoria.
