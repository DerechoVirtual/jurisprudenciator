---
name: sociedades-y-registros
description: Consulta en Jurisprudenciator los datos registrales de una sociedad y la doctrina registral. Úsala cuando haya que identificar a una empresa por su nombre o su CIF antes de demandarla, requerirla o contratar con ella; saber quién es su administrador o apoderado, su domicilio social, si está disuelta, en concurso o en liquidación; ver los actos publicados en el BORME; o buscar resoluciones de la Dirección General de Seguridad Jurídica y Fe Pública sobre una calificación del Registro de la Propiedad o Mercantil.
---

# Sociedades y registros

## Pasos: datos de una sociedad

1. **`buscar_empresa_mercantil`** por denominación o CIF. Devuelve estado, domicilio,
   administradores y apoderados y los últimos actos inscritos.
2. Si hay varias sociedades con nombre parecido, enséñalas con su CIF y domicilio y confirma cuál
   es antes de seguir: demandar a la sociedad equivocada es un error caro.
3. Para los actos de una fecha, `sumario_borme` y `leer_boe` con la publicación.
4. **Entrega:** denominación exacta, CIF, domicilio social, órgano de administración con nombres
   y fecha de nombramiento, situación (activa, disuelta, en liquidación, en concurso) y fecha del
   último acto. Indica la fecha de la consulta.

**Hecho cuando:** la denominación, el CIF y el administrador citados son los que devolvió la
herramienta.

## Pasos: doctrina registral

1. **`buscar_resoluciones_registrales`** con `consulta` (el defecto o la cuestión: «tracto
   sucesivo», «poder insuficiente», «retribución de administradores»), y `desde`/`hasta` si
   importa el periodo; o `referencia` BOE-A si ya se conoce.
2. **`leer_resolucion_registral`** con la `referencia` para la ficha, el texto y el enlace
   oficial (`inicio` para continuar si el texto se corta).
3. Cita la resolución por su fecha, la referencia BOE-A y el párrafo literal. Si el asunto llegó
   a los tribunales, completa con `buscar_sentencias`.

## Reglas

- Lo publicado puede ir por detrás del Registro: para un acto con consecuencias (demanda,
  requerimiento, firma), recomienda nota o certificación del Registro Mercantil.
- Personas físicas: estas herramientas son para sociedades; no busques particulares.
- Sin conector (no aparecen las herramientas o `estado` falla): dilo e indica
  https://jurisprudenciator.com/instalacion.
