# Inventario (prototipo)

App separada de la web de El Seteo. No está conectada a `elseteo-web/` ni a `elseteo.com`. Se integra después.

## Qué hace

- **Escanear:** la cámara lee el código de barras. Si el producto existe, abre su hoja. Si no, crea el producto con ese código. También se puede escribir el número a mano.
- **Productos y stock:** cuadros por categoría (Bebida, Comida, Merch, Otro), cada uno con icono, precio y stock como **23/30** (lo que queda / lo que ingresó en total). Tocar un cuadro abre el panel con Vender, Editar stock y Editar producto. Hay búsqueda, y los productos sin código se manejan igual desde aquí.
- **Datos de prueba:** botones para cargar 9 productos de ejemplo y borrarlos sin tocar los reales.
- **Vender:** el botón abre un resumen (cantidad, total, cuánto queda) y solo registra al tocar "Confirmar venta". No deja vender más de lo que hay en stock.
- **Entrada y conteo:** entrada suma stock. Conteo fija el stock al número que cuentas y registra la diferencia.
- **Contabilidad:** tarjetas de ventas de hoy, unidades, ventas vigentes y total. Debajo, todos los movimientos con su fecha, producto y monto.
- **Errores:** "Marcar error" solo pone una marca, no cambia nada. "Revertir" crea un movimiento de reversa que devuelve el stock y quita el dinero. El original queda visible tachado como anulado. No se borra nada.
- **Respaldo:** "Respaldo" descarga un JSON. "Restaurar" lo carga y pide confirmación antes de reemplazar los datos. "Exportar CSV" baja la contabilidad para abrirla en Excel.
- **Sin internet:** la app y el lector de códigos viven en la carpeta (`vendor/zxing.min.js`, MIT). Después de la primera carga funciona sin señal.

## Dónde se guardan los datos

En el navegador del celular (localStorage). Son **datos locales**: si se borra el historial del navegador o se cambia de celular, se pierden. Por eso conviene descargar el respaldo al cierre de cada evento. Pasar los datos a una base de datos compartida es el siguiente paso al integrarla.

## Cómo abrirla en iPhone

La cámara solo funciona en **HTTPS** (o localhost). Abrir el archivo directamente no basta. Opciones:

1. **GitHub Pages** del repo (gratis, HTTPS). Hay que activarlo en el repo. Lo hace Davos o quien administre el repo.
2. **Cloudflare Pages** en la cuenta de Julián, si prefieren.
3. **Pruebas locales** en el mismo Wi-Fi: no sirven para la cámara del iPhone porque no hay HTTPS.

Después de abrirla en Safari, tocar Compartir → "Añadir a pantalla de inicio" para usarla como app.

## Cómo se probó

- Flujo completo en navegador (Chromium, pantalla de iPhone 390 px): crear productos, código duplicado, venta con confirmación, límite de stock, conteo, contabilidad, marcar y revertir, persistencia tras recargar.
- Lectura de código de barras con la cámara (video de prueba con un EAN-13 generado): lee el código y abre el formulario de producto.
- **No probado:** la cámara real de un iPhone y Safari. Eso hay que comprobarlo en el celular.

## Decisiones tomadas (revisar)

- Moneda: pesos colombianos (COP), sin decimales. Se cambia en `index.html` (`MONEY`).
- Categorías fijas: Bebida, Comida, Merch, Otro.
- Alerta de "pocas": 3 unidades o menos (`LOW`).
- Costo del producto es opcional y solo se guarda; todavía no entra en ningún cálculo.
- Pendiente: vender sin código tiene un solo botón por producto (no hay botones grandes con foto).

## Preguntas abiertas

Ver el mensaje del hilo. Faltan: fecha del próximo evento, cuántas personas venderían a la vez, tipo de celular (iPhone o Android) y si se cuenta plata (efectivo, transferencia) además de unidades.
