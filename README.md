# Prime Collective: tienda en línea

Tienda hecha con Next.js. Productos desde `src/data/products.json`, marca en `src/config/brand.ts` y colores en `src/app/globals.css`.

## Qué hace
- Portada, tienda con filtros por categoría, talla y precio, ficha de producto y carrito.
- Checkout con Zelle, USDT y Pago Móvil. El Pago Móvil se calcula con la tasa Binance y queda fijado en el pedido.
- Factura del pedido, con los datos de pago y subida del comprobante (imagen o PDF).
- Panel privado en `/admin`: ver pedidos y comprobantes, confirmar pago, marcar entregado o cancelar, y cambiar la tasa.
- El stock disponible es el stock inicial menos los pedidos no cancelados.

## Publicar en Vercel
1. Importa este repositorio en Vercel.
2. En **Storage**, crea un almacenamiento **Blob** y conéctalo al proyecto (agrega `BLOB_READ_WRITE_TOKEN` solo).
3. En **Settings > Environment Variables**, carga las variables de `.env.example` (mínimo `ADMIN_PASSWORD` y los datos de pago).
4. Haz un nuevo despliegue y abre `/admin` para comprobar que entras.
5. En **Settings > Domains**, agrega tu dominio.

Sin `BLOB_READ_WRITE_TOKEN` los pedidos se guardan en la carpeta local `.data`, que no sirve en Vercel.

## Agregar fotos
Copia las fotos a `public/products/` y agrega sus rutas en el campo `images` del producto en `src/data/products.json`, por ejemplo `"images": ["/products/crest-oversized-hoodie-1.jpg"]`.

## Límites conocidos
- La tasa Binance sale del buscador público de anuncios P2P, que no es una API oficial. Si falla, se usa la última tasa guardada o la manual.
- Los pedidos se guardan como archivos en Blob, pensado para un volumen pequeño.
- El comprobante pesa como máximo 4 MB, por el límite de las funciones de Vercel.

## Desarrollo
```
npm install
npm run dev
```
