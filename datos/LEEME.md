# public/datos

Archivos estáticos con datos **agregados** que publica el sitio. Ninguno tiene filas por persona.

| Archivo | Qué es | De dónde sale |
|---|---|---|
| `observatorio.json` | Datos del visor del Observatorio Escuela al Trabajo. El visor ya no se muestra aquí: pasa al sitio Memories Saber 11 (decisión de Ferley, 2-dic-2026). No borrar hasta que ese sitio los tenga. | `scripts/observatorio/` (ver su README) |
| `memories-cifras.csv` | Todas las cifras de «Memories en cifras» de `/datos` | `src/data/cifras.js` |
| `memories-mujeres-tic-c6766-2026.csv` | Proyecto C6766-2026: personas por sexo y mujeres por edad | `src/data/cifras.js` |
| `contexto-medicina-legal-arauca-saravena-2025.csv` | Medicina Legal 2025 (preliminar), Arauca y Saravena por contexto y sexo | `src/data/cifras.js` |

Los CSV se generan con `npm run datos:csv` (`scripts/generar-csv-cifras.mjs`). Si cambias una cifra en
`src/data/cifras.js`, vuelve a generarlos para que la página y las descargas coincidan.

Reglas:
- Cada fila lleva su fuente, la fecha de la fuente y el enlace.
- En las cifras de la Fundación, los grupos de menos de 10 personas se publican como «menos de 10» (igual que el Observatorio).
- Lo que no tiene fuente verificable no se publica como cifra: va en `POR_CONFIRMAR` de `src/data/cifras.js`.
- Supresión complementaria: si una celda «menos de 10» se puede despejar restando de un total publicado, se une con otra fila (panel Mujeres-Datos-Mercado, 2-dic-2026; ver `docs/panel-mdm/`).
- En Medicina Legal, las celdas de Saravena por debajo de 10 también se publican como «menos de 10»; el dato completo está en datos.gov.co.
- Licencia de los datos propios de la Fundación: [por confirmar]. Los datos de terceros (Medicina Legal) conservan los términos de su fuente.
- El acompañamiento psicológico es confidencial y no se publica, ni siquiera agregado (decisión de Ferley, 2-dic-2026).
- Contexto: solo violencias basadas en género e intrafamiliar en Arauca (Medicina Legal). ENUT y GEIH salieron de Datos.
- `observatorio.json` ya no se muestra en este sitio; se moverá fuera de `public/` cuando el sitio Memories Saber 11 tenga su copia.
