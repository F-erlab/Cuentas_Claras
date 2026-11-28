# Cuentas Claras

Control de gastos e ingresos en guaraníes: movimientos, gastos fijos, topes por categoría, metas de ahorro, gráficos y exportación a CSV.

**Abrir la app:** https://f-erlab.github.io/Cuentas_Claras/

## Instalarla en el teléfono

- **Android (Chrome):** abrí el link, tocá el menú ⋮ y elegí **Agregar a la pantalla principal** (o **Instalar app**).
- **iPhone (Safari):** abrí el link, tocá **Compartir** y elegí **Agregar a inicio**.

Queda con su propio ícono y abre sin internet.

## Dónde quedan los datos

Los datos se guardan **solo en el dispositivo** donde usás la app (en el almacenamiento del navegador). No se suben a ningún servidor ni a este repositorio.

- Hacé cada tanto una **copia de respaldo** desde *Ajustes → Copia de respaldo*.
- Para pasar los datos a otro dispositivo: exportá la copia en uno e importala en el otro (*Ajustes → Importar*).
- Si borrás los datos del navegador o desinstalás la app, se pierde lo que no tengas respaldado.

## Archivos

- `index.html`: la app completa (HTML, CSS y JavaScript en un solo archivo).
- `manifest.webmanifest` e `icons/`: nombre e ícono para instalarla.
- `sw.js`: permite abrirla sin conexión. Al publicar cambios, subí el número de `VERSION`.
