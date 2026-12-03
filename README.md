# DL CATÁLOGO · Vende más por WhatsApp

App de **DL COMPANY -TECHNOLOGY-** para que negocios y emprendedores tengan su catálogo en un enlace y reciban los pedidos organizados por WhatsApp.

**Enlace:** https://dl-company-technology.github.io/DL-Catalogo/
**Catálogo de una tienda:** `https://dl-company-technology.github.io/DL-Catalogo/?t=ENLACE-DE-LA-TIENDA`

## Para el dueño del negocio
- **Crear catálogo** sin cuenta: nombre del negocio, WhatsApp y enlace (se arma solo y revisa si está disponible). Recibe una **clave** para entrar desde otro celular ("Ya tengo catálogo").
- **Inicio:** su enlace con Compartir (mensaje listo con el enlace y productos), Copiar y Ver; pedidos nuevos, visitas de hoy y de 7 días, lista "Deja listo tu catálogo" y últimos pedidos.
- **Productos:** foto (cámara o galería, se achica a WebP de 900 px antes de subir), nombre, precio, precio antes (oferta), descripción, categoría, disponible/agotado (interruptor) y destacado (PRO). Categorías con orden.
- **Pedidos:** llegan en vivo (cada 45 s con la app abierta y al volver a ella), con aviso. Estados: nuevo, confirmado, entregado, cancelado. Botón para escribirle al cliente.
- **Mi tienda:** logo, nombre, WhatsApp, descripción, horario, color del catálogo, domicilio (costo y zonas) y/o recoger (dirección), medios de pago (Nequi, llave Bre-B, otro, efectivo), aviso destacado (PRO), clave para otro celular. Se guarda solo.
- Todo se publica solo en la nube al cambiarlo (con aviso si no hay internet).

## Para restaurantes y comidas rápidas
- **Opciones y adiciones por producto:** grupos "Elige 1" o "Elige varias", obligatorios u opcionales, cada opción con precio extra. Plantillas rápidas: Tamaño, Término, Adiciones, Bebida, Quitar. El cliente las elige y el precio se suma solo; en el pedido sale "Hamburguesa doble (Mediana, Extra queso)".
- **Horario de atención:** por día, con horarios que pasan la medianoche. El catálogo muestra "🟢 Abierto · cierra 10 p. m." o "🔴 Cerrado · abre mañana 8 a. m." y no deja enviar pedidos cuando está cerrado. Botón **Cerrar ahora** (también en Inicio) para pausar pedidos.
- **Tiempo de entrega/preparación** visible en el catálogo y en el pedido.
- **Pedidos desde la mesa (QR):** el dueño pone cuántas mesas tiene e imprime una hoja con un QR por mesa (`?t=tienda&mesa=N`). El cliente pide sin dirección ni celular obligatorio y el pedido llega con "🍽️ Mesa N".

## Para el cliente (catálogo público)
Cabecera con logo y color de la tienda, buscador, categorías, productos en cuadrícula (agotado, oferta, destacados primero en PRO), detalle con cantidad, carrito guardado, entrega (domicilio/recoger), datos del cliente (se recuerdan), medio de pago y nota. El pedido se guarda (con número) y se abre WhatsApp de la tienda con el mensaje organizado ("Vengo de tu catálogo"). En plan Gratis el catálogo muestra "Catálogo creado con DL CATÁLOGO · Crea el tuyo gratis" (publicidad para la app).

## Planes
- **Gratis:** hasta 15 productos, pedidos ilimitados, anuncio de DL CATÁLOGO.
- **PRO:** pago único de $20.000 COP o US$7: hasta 400 productos, sin anuncio de DL, aviso destacado, productos destacados, código para hasta 3 celulares. El PRO queda ligado a la tienda (lo ven todos los celulares del dueño).

## Nube (Supabase, proyecto de DL COMANDA PRO)
- Tablas: `catalogo_tiendas` (enlace, hash de la clave, datos, código PRO, visitas, pedidos), `catalogo_pedidos`, `catalogo_vistas` (visitas por día), `catalogo_codigos`, `catalogo_fallos`. RLS activo: todo pasa por funciones.
- Funciones: `catalogo_libre`, `catalogo_crear`, `catalogo_guardar` (recorta a 15 productos si no es PRO), `catalogo_dueno`, `catalogo_pedidos_lista`, `catalogo_pedido_estado`, `catalogo_publico`, `catalogo_pedir`; códigos PRO (`catalogo_canjear`, `catalogo_verificar`, `catalogo_generar`, …) y panel (`catalogo_admin_resumen`, `catalogo_tiendas_lista`, `catalogo_tienda_activa`, `catalogo_admin_pro`).
- Fotos: bucket público `catalogo` (máx. 400 KB por foto). La función `catalogo-fotos` revisa el enlace y la clave y entrega un enlace firmado para subir; también borra fotos que ya no se usan.

## Panel de administrador
5 toques al logo de DL CATÁLOGO (encabezado) o al de DL COMPANY (pie), con `?admin`, o el botón 🛠️ que aparece en el celular del dueño. Ingreso con correo y contraseña de DL COMPANY. Pestañas: Resumen (ventas, códigos, catálogos, pedidos), Códigos (generar y enviar por WhatsApp), Tiendas (ver, escribir al dueño, suspender) y Visitas.

## ARIA
Asistente de soporte cargado solo en la vista del dueño (`DL_CHAT_APP = "catalogo"`), con planes y respuestas propias de DL CATÁLOGO en la configuración de ARIA.

## Pendiente
- Crear el producto "DL CATÁLOGO PRO" (US$7) en Dodo Payments, pegar el enlace en `CFG.DODO_LINK` y agregar su id en la función de pagos para que PRO se active solo.

## Publicar cambios
Sube la versión de `CACHE` en `sw.js` cada vez que cambies la app.
