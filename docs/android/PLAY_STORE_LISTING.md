# Ficha de Google Play y notas de versión — borrador

Borrador de trabajo para la versión 1.0 (`versionCode 1`). No se ha enviado a
Play Console. Los textos deben revisarse con el titular antes de publicarse y
no sustituyen la política de privacidad ni el formulario de Data Safety, que
siguen pendientes según [PLAY_PRIVACY_READINESS.md](PLAY_PRIVACY_READINESS.md)
y la [matriz factual](../privacy/FACTUAL_MATRIX.md).

## Datos básicos

| Campo | Valor propuesto | Estado |
|---|---|---|
| Nombre de la app (máx. 30) | Casa de Música Castillo | Coincide con `appName` en `capacitor.config.ts` |
| ID de aplicación | `com.casademusicacastillo.app` | Definido en el proyecto |
| Categoría | Compras | Por confirmar con el titular |
| Etiquetas sugeridas | Compras, música | Por confirmar |
| Idioma predeterminado | Español (México) – es-419 | Por confirmar |
| Precio | Gratis | Por confirmar |
| Anuncios | No contiene anuncios | El proyecto no añade SDK de anuncios ni analítica |
| Correo de contacto | Pendiente | Lo define el titular; no inventar |
| URL de política de privacidad | Pendiente | Requiere URL HTTPS pública aprobada |

## Descripción breve (máx. 80 caracteres)

Opción A (63 caracteres):

> Instrumentos musicales y accesorios de Casa de Música Castillo.

Opción B (73 caracteres):

> Explora el catálogo, guarda favoritos y consulta tus pedidos en un lugar.

## Descripción completa (máx. 4000 caracteres)

> Casa de Música Castillo ahora en tu teléfono. Consulta instrumentos
> musicales y accesorios, revisa sus detalles y lleva el control de tus
> compras desde la app.
>
> Con la app puedes:
>
> • Explorar el catálogo por categorías y buscar productos por nombre.
> • Ver el detalle de cada producto antes de decidir.
> • Guardar tus productos favoritos para encontrarlos después.
> • Agregar productos al carrito y ver cuántas unidades llevas.
> • Realizar el proceso de compra (checkout).
> • Consultar el estado de tus pedidos y el detalle de cada uno.
> • Crear tu cuenta, iniciar sesión y recuperar tu contraseña.
> • Consultar y actualizar los datos de tu perfil.
>
> La app usa la misma cuenta y el mismo catálogo que la tienda en línea de
> Casa de Música Castillo.

Antes de publicar, confirmar con el titular que cada función listada está
activa en producción (en especial checkout y pagos, que dependen de la
configuración del backend según la matriz factual). Quitar de la lista lo que
no esté habilitado.

## Notas de la versión 1.0 (máx. 500 caracteres)

> Primera versión de la app de Casa de Música Castillo: catálogo con búsqueda
> y categorías, detalle de productos, favoritos, carrito, compra, historial y
> detalle de pedidos, registro, inicio de sesión, recuperación de contraseña
> y perfil.

## Recursos gráficos necesarios

| Recurso | Requisito de Google Play | Estado |
|---|---|---|
| Icono | PNG 512 × 512, 32 bits, máx. 1 MB | Pendiente |
| Gráfico destacado | PNG o JPG 1024 × 500 | Pendiente |
| Capturas de teléfono | Mínimo 2, recomendado 4 a 8, entre 320 y 3840 px por lado | Pendiente |

Capturas sugeridas, tomadas de la app conectada al backend de producción con
una cuenta de prueba, nunca de los datos DEMO:

1. Pantalla de inicio con categorías.
2. Catálogo con búsqueda.
3. Detalle de producto.
4. Carrito.
5. Mis pedidos.
6. Detalle de pedido.

## Antes de enviar

- [ ] Titular aprueba nombre, categoría, textos y contacto.
- [ ] Política de privacidad publicada en una URL HTTPS pública.
- [ ] Formulario de Data Safety completado con datos verificados.
- [ ] Mecanismo de eliminación de cuenta disponible (app y web).
- [ ] AAB firmado según [RELEASE.md](RELEASE.md).
- [ ] Capturas y recursos gráficos listos.
- [ ] Cuenta de revisión para Google entregada por canal privado.
