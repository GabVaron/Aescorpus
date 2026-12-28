# Aescorpus

Landing de la marca Aescorpus y página pública donde el cliente ve los datos de su lote al escanear el QR del producto.

Es HTML, CSS y JavaScript sin dependencias ni paso de build. GitHub Pages publica la rama `main` en https://gabvaron.github.io/Aescorpus/

## De dónde salen los datos

Planifinca es la única fuente. `index.html` toma el código de la dirección y consulta dos funciones públicas de solo lectura:

- `trazabilidad_publica`: producto, peso, fechas, municipios e ingredientes de la lata.
- `record_publico`: la línea de tiempo que publicó la finca.

Reglas:

- No escribas datos de lotes en este repo. Si un dato no viene de Planifinca, no se muestra.
- Un código sin línea de tiempo publicada muestra "Lote no encontrado". Se publica desde Planifinca.
- La clave que está en la página es la pública (`anon`). Nunca pongas aquí una `service_role`.
- Las etiquetas se imprimen desde Planifinca.
- Las frases automáticas de la línea de tiempo se traducen al inglés con las reglas de `trDetalle`, en `app/t/[codigo]/page.tsx` del repo de Planifinca. Si cambian allá, cámbialas aquí.

## Direcciones que no se pueden cambiar

Hay etiquetas impresas que apuntan a ellas:

- `https://gabvaron.github.io/Aescorpus/?lot=CODIGO&pack=...&exp=...`
- `https://gabvaron.github.io/Aescorpus/?d=LOT:CODIGO|PROD:...|ORIG:...|PACK:...|EXP:...|OP:...`
- `https://gabvaron.github.io/Aescorpus/aescorpus-trace-ashwagandha.html`, con los mismos parámetros. Redirige a `index.html`.

La página solo usa el código. Ignora los demás valores, porque cualquiera puede cambiarlos en la dirección.

Añade `&lang=es` para verla en español. El inglés es el idioma por defecto.

## Probar en local

Abre la carpeta con cualquier servidor estático, por ejemplo `npx serve`, y entra con `?lot=CODIGO`.
