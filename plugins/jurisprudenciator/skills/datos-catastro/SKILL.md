---
name: datos-catastro
description: Consulta en Jurisprudenciator los datos catastrales de un inmueble o una finca. Úsala cuando den una dirección, una referencia catastral, un polígono y parcela o unas coordenadas y haga falta identificar el inmueble; cuando pidan la referencia catastral, la superficie, el uso, el año de construcción, el coeficiente de participación o las fincas colindantes; y al preparar una compraventa, un arrendamiento, una herencia, una división de cosa común, un deslinde, un desahucio o una demanda que deba describir una finca.
---

# Datos catastrales de un inmueble

## Pasos

1. **`consultar_catastro`** con el dato que haya: referencia catastral (14 o 20 caracteres),
   dirección y municipio (planta y puerta si se saben), municipio + polígono + parcela (rústica)
   o coordenadas (con radio, para ver las colindantes).
2. **Si la dirección no casa**, `callejero_catastro` para dar con el nombre oficial de la vía y
   repite la consulta. Si el portal tiene varios inmuebles, la herramienta lista sus referencias:
   pregunta cuál es o elige por planta y puerta.
3. **Entrega** la ficha: referencia catastral, localización, clase y uso, superficie construida y
   de parcela, año de construcción, coeficiente de participación, construcciones por planta y
   destino (o cultivos por subparcela en rústica) y el enlace a la ficha oficial.
4. **En un escrito**, describe la finca con esos datos y avisa de lo que haya que completar con
   la nota simple del Registro de la Propiedad (titular, cargas, linderos registrales).

**Hecho cuando:** la referencia catastral y las superficies citadas son las que devolvió la
herramienta.

## Reglas

- El Catastro no da el titular ni el valor catastral (son datos protegidos): dilo y no los
  estimes. Se obtienen con certificación catastral del titular o por requerimiento judicial.
- País Vasco y Navarra tienen catastro foral y no están cubiertos: remite a su Diputación.
- Si la herramienta corrige la vía («se ha entendido…»), repite esa aclaración al abogado: una
  dirección cambiada en silencio no puede ir a un escrito.
- Catastro y Registro pueden no coincidir en superficie o linderos; señala la discrepancia.
- Sin conector (no aparecen las herramientas o `estado` falla): dilo e indica
  https://jurisprudenciator.com/instalacion.
