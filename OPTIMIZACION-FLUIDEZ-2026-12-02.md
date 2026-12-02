# Fluidez de BCA - 2 de diciembre de 2026

## Causa y correccion

El inventario reconstruia sus filas y metricas en cada render, incluso cuando
catalogo, existencias y filtros eran iguales. Ahora conserva una unica firma
de esos datos y reutiliza el DOM. Los filtros de categoria se normalizan antes
de comparar; cambios dentro de productos o metadatos tambien invalidan la firma.
El calculo del formulario sigue actualizandose con sus valores sin guardar.

Se conserva la pintura progresiva existente: tandas de hasta 20 filas y un
presupuesto de preparacion de 4 ms; las secciones ocultas pausan y continuan
al volver. No se alteran formulas, permisos, validaciones, persistencia,
consultas ni operaciones del negocio. La cache de recursos cambia a
`20261202-fluid-inventory-v1` para distribuir la version nueva.

## Evidencia

Chrome local, 1500 productos y 50 renders identicos, misma prueba funcional:

| Medida | Antes | Despues |
| --- | ---: | ---: |
| Mayor tiempo sincronico de render | 38.6 ms | 12.7 ms |
| Filas presentes al medir despues de los renders | 20 | 1500 |
| Nodos eliminados durante los renders | 4960 | 0 |
| Foco conservado en la accion original | No | Si |

Son mediciones locales de render, no de la latencia de la red. La prueba exige
conservacion de nodos/foco y datos correctos, sin depender de esos tiempos exactos.

## Prevencion de regresiones

Verificacion completa del repositorio: 417 pruebas aprobadas, cero fallos,
cancelaciones u omisiones. Incluye pruebas de navegador y persistencia, con
`playwright-core`, `fake-indexeddb` y `@electric-sql/pglite` disponibles solo
para QA. Revision independiente sin hallazgos criticos o importantes.

`tests/inventory-render-reuse-browser.test.cjs` verifica reutilizacion repetida,
cambios de nombre/precio/categoria/stock/costo/unidad/codigo/minimo/barcode,
filtros, catalogo vacio y pausa/reanudacion de una pintura parcial. Se ejecuta
en `.github/workflows/performance-regression.yml` junto a las pruebas existentes
de jornadas largas, navegacion, compras y lectores de codigos.

Ejecutar con Node y `playwright-core` disponible, usando `CHROME_PATH` si el
navegador esta fuera de la ubicacion predeterminada:

```text
node --test --test-concurrency=1 --test-timeout=120000 tests/inventory-render-reuse-browser.test.cjs
```

La memoria de la firma permanece acotada a una version del catalogo. Los datos
reales invalidan la vista; no se utiliza una copia indefinida de inventario.
Las pruebas automaticas detectan regresiones futuras; no sustituyen medir el
equipo y la red cuando aparezca una causa diferente de lentitud.
