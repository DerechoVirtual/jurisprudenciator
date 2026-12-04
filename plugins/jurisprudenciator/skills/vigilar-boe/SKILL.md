---
name: vigilar-boe
description: Consulta con Jurisprudenciator lo publicado en el BOE y en el BORME. Úsala cuando pregunten qué ha salido hoy o un día concreto en el BOE, por novedades legislativas de una materia o un periodo, por convocatorias de oposiciones, subvenciones o ayudas, por edictos, notificaciones, subastas o anuncios a nombre de una persona o un NIF, o por los actos del Registro Mercantil publicados en una fecha.
---

# Vigilar el BOE y el BORME

## Qué herramienta usar

| Necesidad | Herramienta |
|---|---|
| Todo lo publicado en el BOE un día | `sumario_boe` |
| Publicaciones de un periodo (hasta 31 días) por texto o por NIF: edictos, notificaciones, subastas, convocatorias | `novedades_boe` |
| Normas por materia sin fecha cerrada | `buscar_boe` |
| Actos del Registro Mercantil publicados un día | `sumario_borme` |
| Abrir el texto de una publicación | `leer_boe` |

## Pasos

1. Fija la fecha o el periodo. «Hoy», «esta semana» o «el mes pasado» se convierten a fechas
   concretas antes de llamar; un periodo de más de 31 días se parte en tramos consecutivos.
2. Llama a la herramienta de la tabla y filtra por lo que interesa al despacho (sección,
   departamento, materia, nombre o NIF).
3. Abre con `leer_boe` las publicaciones que haya que resumir o cuyo plazo haya que calcular.
4. Entrega una lista con título, referencia (BOE-A-…, BOE-B-…), fecha, enlace oficial y una línea
   con lo que cambia o lo que exige; en convocatorias y edictos, el plazo y desde qué día cuenta.

**Hecho cuando:** cada publicación citada lleva su referencia y su fecha tal como las devolvió la
herramienta.

## Reglas

- Si no hay publicaciones, dilo con el periodo y los términos buscados; no rellenes con normas
  que recuerdes.
- Los plazos calculados son una ayuda: indica la norma que los fija y que deben verificarse.
- Sin conector (no aparecen las herramientas o `estado` falla): dilo e indica
  https://jurisprudenciator.com/instalacion.
