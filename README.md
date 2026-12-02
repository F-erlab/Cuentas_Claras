# Cuentas Claras

Control de gastos e ingresos en guaraníes: movimientos, gastos fijos, topes por categoría, metas de ahorro, gráficos y exportación a CSV.

**Abrir la app:** https://f-erlab.github.io/Cuentas_Claras/

## Instalarla en el teléfono

- **Android (Chrome):** abrí el link, tocá el menú ⋮ y elegí **Agregar a la pantalla principal** (o **Instalar app**).
- **iPhone (Safari):** abrí el link, tocá **Compartir** y elegí **Agregar a inicio**.

Queda con su propio ícono y abre sin internet.

## Tu saldo de mes a mes

Lo que te sobra (o te falta) en un mes pasa al siguiente. El Resumen muestra **lo que tenés ahora**, lo que te queda a fin de mes contando los fijos que faltan cobrar o pagar, y cuánto podés gastar por día. En *Ajustes → Tu saldo* podés cargar con cuánto empezaste o ajustar al saldo real de tu banco.

Las transferencias que entran y salen por el mismo monto (plata que solo pasó por tu cuenta) se pueden marcar como internas: no cuentan como ingreso ni gasto.

## Escanear tickets

En **Agregar** (o en *Movimientos*) tocá **Escanear ticket** y sacale una foto. La app lee el total, la fecha y el comercio, y sugiere la categoría. Siempre revisá los datos antes de guardar.

La lectura se hace en el propio teléfono: la foto no se envía a ningún servidor. La primera vez hace falta internet para bajar el lector de texto (unos pocos MB); después funciona sin conexión.

## Importar extractos del banco

En *Movimientos* o *Ajustes* tocá **Importar extracto** y elegí el archivo que bajaste de la web de tu banco en **Excel (.xlsx, .xls) o CSV**. Los PDF no se pueden leer.

- La app detecta las columnas de fecha, descripción y montos; si se equivoca, las cambiás a mano.
- Desmarca los movimientos que ya tenías cargados y los que coinciden con un gasto fijo.
- Sugiere categorías y recuerda las que elegís para la próxima importación.

## Dónde quedan los datos

Los datos se guardan **solo en el dispositivo** donde usás la app (en el almacenamiento del navegador). No se suben a ningún servidor ni a este repositorio.

- Hacé cada tanto una **copia de respaldo** desde *Ajustes → Copia de respaldo*.
- Para pasar los datos a otro dispositivo: exportá la copia en uno e importala en el otro (*Ajustes → Importar*).
- Si borrás los datos del navegador o desinstalás la app, se pierde lo que no tengas respaldado.

## Archivos

- `index.html`: la app completa (HTML, CSS y JavaScript en un solo archivo).
- `manifest.webmanifest` e `icons/`: nombre e ícono para instalarla.
- `sw.js`: permite abrirla sin conexión. Al publicar cambios, subí el número de `VERSION`.
