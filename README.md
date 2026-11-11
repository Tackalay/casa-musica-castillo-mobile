# Casa de Música Castillo - Aplicación Móvil

Aplicación móvil desarrollada como extensión del sistema de comercio
electrónico Casa de Música Castillo.

Permite a los clientes acceder desde dispositivos móviles a las principales
funcionalidades de la plataforma: autenticación, catálogo, búsqueda de
productos, favoritos, carrito, checkout, pedidos y perfil de usuario.

## Objetivo

Desarrollar una aplicación móvil para Casa de Música Castillo que permita a
los clientes consultar y adquirir instrumentos musicales y accesorios desde
dispositivos móviles, reutilizando los servicios disponibles en la API REST
del sistema existente.

## Tecnologías utilizadas

- Ionic 9 + Angular 22
- TypeScript
- Capacitor 8 (Android)
- Vitest para pruebas unitarias, de integración y de regresión
- Maestro para flujos de prueba en Android
- Backend: API REST en Spring Boot con PostgreSQL
- Git y GitHub (GitHub Actions para CI)

## Arquitectura general

La aplicación móvil funciona como cliente del backend existente de
Casa de Música Castillo.

```text
Aplicación móvil (Ionic + Angular + Capacitor)
        ↓  HTTPS / JSON
API REST (Spring Boot)
        ↓
PostgreSQL
```

El código de la aplicación está en `src/app`, organizado por funcionalidad en
`src/app/features` (auth, catalog, cart, checkout, favorites, orders,
profile, home, privacy, entre otras). Los orígenes del backend de cada
entorno se centralizan en `src/environments/environment-settings.ts`.

## Funcionalidades principales

- Inicio de sesión.
- Registro de clientes.
- Recuperación de contraseña.
- Pantalla de inicio.
- Consulta del catálogo.
- Búsqueda de productos.
- Consulta del detalle de un producto.
- Gestión de favoritos.
- Carrito de compras.
- Checkout.
- Consulta de pedidos.
- Detalle de pedidos.
- Consulta y modificación del perfil.

## Requisitos de desarrollo

- Node.js 22 y npm
- Ionic CLI (opcional, para `ionic serve`)
- Para Android: Android Studio, Android SDK (platform 36 y build-tools),
  JDK 21 y las variables `ANDROID_HOME` y `JAVA_HOME` configuradas

## Instalación

Clonar el repositorio e instalar dependencias:

```bash
git clone https://github.com/IvanRamirezFrancisco/casa-musica-castillo-mobile.git
cd casa-musica-castillo-mobile
npm ci
```

## Ejecución en navegador

```bash
npm start
```

Abre http://localhost:4200. En desarrollo la aplicación usa el backend local
en `http://localhost:8080`, que debe estar levantado.

Para probar la configuración de producción en el navegador desde el origen
previsto:

```bash
npm start -- --configuration production --port 4200
```

El puerto es parte del origen CORS. Si está ocupado, detén tu servidor
anterior o identifica el proceso con `Get-NetTCPConnection -LocalPort 4200`
antes de decidir cómo liberarlo. Aceptar otro puerto cambia el origen y el
backend debe autorizarlo explícitamente.

Consulta la [guía de conexión REST](docs/api-connection.md) para comprobar el
origen y el destino de cada variante, y la
[guía de entornos](docs/android/ENVIRONMENTS.md) para la tabla completa.

## Compilación para Android

| Comando | Resultado |
|---|---|
| `npm run android:debug` | APK de depuración contra el backend local (emulador) |
| `npm run android:demo` | APK de depuración con datos de demostración (para Maestro) |
| `npm run android:release` | APK y AAB de producción sin firma de distribución |
| `npm run android:verify-release` | Verificación estática del build de Release |

Los paquetes se generan en `reports/android-packages/`.

- En el emulador Android, `10.0.2.2` apunta al PC anfitrión.
- En un teléfono físico se necesita el build `device` y un destino de pruebas
  autorizado, como el túnel `adb reverse` descrito en
  [ENVIRONMENTS.md](docs/android/ENVIRONMENTS.md) y en la guía de TT-05.
- La variante de producción apunta al backend HTTPS en Render.

Detalles de firma y publicación: [docs/android/RELEASE.md](docs/android/RELEASE.md).

## Pruebas

```bash
npm test                  # pruebas unitarias
npm run test:integration  # pruebas de integración
npm run test:regression   # pruebas de regresión
npm run test:coverage     # cobertura
npm run lint              # análisis estático
```

Más información en [test/README.md](test/README.md) y en el
[plan de pruebas](docs/testing/TEST_PLAN.md).

## Documentación

- [docs/android](docs/android): entornos, release y preparación para Play Store.
- [docs/testing](docs/testing): plan, matriz de trazabilidad y resultados de pruebas.
- [docs/devops](docs/devops): pipelines de CI/CD.
- [docs/security](docs/security) y [docs/privacy](docs/privacy): criterios de
  seguridad y privacidad.
