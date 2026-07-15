# YIDRO POS Emergencia

Punto de venta de contingencia para Tiendas Yidro. Se usa cuando el hosting
(pos.yidro.online / yidro.online) está caído y hay clientes en tienda.

## Cómo funciona

- **Mientras el servidor está sano**: la app descarga y guarda en el dispositivo
  el catálogo completo (productos, precios, stock) y la lista de vendedores.
  Se refresca sola cada vez que se abre (si pasó más de 1 hora).
- **Cuando el servidor se cae**: la app sigue funcionando con el catálogo
  guardado. Las ventas se registran localmente en el dispositivo (folio EMG-…).
- **Cuando el servidor vuelve**: las ventas pendientes se suben solas al
  sistema real (`create_order` del POS) con una nota "⚠️ VENTA MODO EMERGENCIA"
  para que queden auditables. También hay botón de sincronización manual.

## Uso en tienda

1. Abrir la app UNA vez con internet en el dispositivo de la caja
   (se instala como PWA: "Agregar a pantalla de inicio").
2. Verificar que diga "Catálogo: N productos".
3. Listo: si el hosting muere, se vende desde acá igual.

## Notas técnicas

- 100% estática (HTML/JS puro), sin build, sin secretos, sin backend propio.
- Habla con `https://pos.yidro.online/api_pos.php` (CORS abierto en ese API).
- Datos locales en `localStorage`; el service worker cachea la app para
  abrir incluso sin internet.
- Las ventas sincronizadas crean órdenes Woo reales con método de pago
  cash/sinpe/card/mixto y vendedor asignado.

⚠️ Este repo es público: NUNCA agregar secretos, tokens ni credenciales.
