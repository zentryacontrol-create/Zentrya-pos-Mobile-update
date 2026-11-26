# Zentrya POS Mobile — proyecto Android (AAB)

Incluye: `MainActivity` (WebView), el puente de impresora `ZentryaPrinterBridge` (Bluetooth clásico SPP), el AndroidManifest con los permisos de Bluetooth, el ícono con tu logo y `index.html` (la app, en `app/src/main/assets/`).

> Este proyecto no se pudo compilar desde donde lo preparé (sin SDK de Android, ni acceso a los repositorios de Google). Compila siguiendo una de las dos opciones; si marca un error, envíame el mensaje exacto.

## Novedades (pantalla de inicio y conexión)
- **Pantalla de inicio:** el icono de Zentrya POS sale centrado, al 20% del ancho de la pantalla, durante 4 segundos y luego entra la aplicación.
- **Sin internet:** si el equipo no tiene conexión muestra «No tienes conexión»; cuando vuelve la red, la aplicación se abre sola en la pantalla principal. (Solo avisa tras ~2,5 s sin red, para no molestar por microcortes.)
- No se pudo compilar ni probar en un Android real desde donde se preparó; si Gradle marca un error, envía el mensaje exacto.

## Novedades de esta versión (1.1.0)
- **index.html** reemplazado por tu última versión de Zentrya POS Mobile.
- **Cámara / código de barras:** permiso de cámara + lector. Si el WebView no trae `BarcodeDetector`, usa ZXing, que ahora viene **dentro de la app** (`assets/zxing-library.min.js`), así funciona también sin internet.
- **Impresora Bluetooth (corregida):** ahora BUSCA impresoras cercanas (no solo las emparejadas), muestra primero las impresoras y oculta teléfonos/otros (botón «Mostrar otros dispositivos»), empareja desde la app, pide los permisos de Bluetooth y reintenta la conexión con 3 métodos distintos.

## Paso 0 — Crear tu llave de firma (una sola vez)
Necesitas Java (keytool). En una terminal:
```
keytool -genkeypair -v -keystore zentrya.jks -alias zentrya -keyalg RSA -keysize 2048 -validity 10000
```
Guarda `zentrya.jks` y las contraseñas en un lugar seguro. **Si la pierdes no podrás actualizar la app en Google Play.** No la subas a ningún sitio público.

## Opción A — Gratis en la nube con GitHub (sin instalar nada)
1. Crea una cuenta en github.com y un repositorio **privado** nuevo.
2. Sube **todo el contenido** de esta carpeta (incluida la carpeta oculta `.github`). Lo más fácil es con GitHub Desktop; en la web, arrastra la carpeta completa.
3. En el repositorio: *Settings › Secrets and variables › Actions › New repository secret*. Crea estos 4:
   - `KEYSTORE_BASE64` → el contenido de `zentrya.jks` en base64 (Mac/Linux: `base64 -i zentrya.jks`; Windows PowerShell: `[Convert]::ToBase64String([IO.File]::ReadAllBytes("zentrya.jks"))`)
   - `KEYSTORE_PASSWORD` → la contraseña del keystore
   - `KEY_ALIAS` → `zentrya`
   - `KEY_PASSWORD` → la contraseña de la llave
4. Pestaña **Actions › Construir AAB (Zentrya POS) › Run workflow**. A los pocos minutos descarga el artefacto **zentrya-pos-aab**: ahí viene `app-release.aab`.

## Opción B — Android Studio (en tu PC)
1. Instala Android Studio y abre esta carpeta (*Open*). Deja que termine de sincronizar Gradle.
2. Crea `keystore.properties` en la carpeta raíz:
   ```
   storeFile=C:/ruta/zentrya.jks
   storePassword=TU_CLAVE
   keyAlias=zentrya
   keyPassword=TU_CLAVE
   ```
3. Menú **Build › Generate Signed App Bundle / APK › Android App Bundle** (o en terminal: `./gradlew bundlePlayRelease`).
4. El archivo queda en `app/build/outputs/bundle/playRelease/app-play-release.aab`.

## Subir a Google Play
Play Console (cuenta de desarrollador, pago único de 25 USD) › Crear app › Producción o Prueba interna › sube el `.aab`. Usa *Play App Signing* cuando lo pida.
Si quieres un APK para instalar directo en un teléfono, usa Android Studio: *Build › Build APK(s)*.

## Notas
- Al abrir la app se muestra tu logo centrado sobre fondo gris claro durante 2 segundos. Para cambiar la duración edita `2000` (milisegundos) en `MainActivity.java`.
- `icono-google-play-512.png` es el ícono de 512×512 para la ficha de Google Play.
- `versionCode` / `versionName` están en `app/build.gradle`. Súbelos cada vez que publiques una versión nueva.
- Apunta a la API 36, la que Google Play exige hoy para apps nuevas. Si tu consola pide otra, cámbiala en `compileSdk` y `targetSdk`.
- Las facturas en PDF se guardan en la carpeta Descargas del teléfono y se abren al terminar.
- La impresora usa Bluetooth clásico (SPP): empareja la impresora primero en Ajustes de Android y luego elige *Conectar* dentro de la app.
- La app carga el HTML incluido en el paquete. Cuando cambie el HTML, reemplaza `app/src/main/assets/index.html` y sube una nueva versión.


## Si la impresora no aparece
1. Enciende la impresora y acércala. Activa el Bluetooth del teléfono (y la Ubicación si tu Android es 11 o anterior).
2. En la app: Impresora → Bluetooth. Acepta los permisos.
3. Toca tu impresora. Si pide PIN, normalmente es 0000 o 1234.
4. Solo funcionan impresoras Bluetooth clásico (SPP). Las que son solo BLE no se conectan con este puente.


## Actualización automática desde GitHub (versión «github»)

El proyecto tiene **dos versiones** (flavors):
- **play** — para Google Play (AAB). **No** trae actualizador (Google Play actualiza la app; Google no permite instalar APK propios dentro de una app de Play).
- **github** — APK que se actualiza sola desde GitHub Releases. Es la que se instala directamente en los equipos.

### Configurar (una vez)
1. Crea un repositorio **público** solo para las actualizaciones (por ejemplo `tu-usuario/zentrya-pos-mobile-update-android`). Ahí solo se suben los APK; **nunca** pongas llaves ni contraseñas.
2. Abre `app/src/github/res/values/update.xml` y escribe `usuario/repositorio` en `zentrya_update_repo`. Mientras esté vacío, el actualizador está apagado.
3. Usa **la misma llave de firma** (`zentrya.jks`) siempre. Si cambia, Android no deja actualizar.

### Publicar una versión nueva
1. Sube `versionCode` (+1) y `versionName` en `app/build.gradle` (ej. `1.1.5`).
2. Pestaña **Actions › Construir APK de GitHub › Run workflow** y descarga el artefacto con el `.apk`.
3. En el repositorio público: **Releases › Draft a new release**, etiqueta `v1.1.5` (igual al `versionName`, con una `v` delante), sube el `.apk` y publica. (Opcional: con los secretos `RELEASES_TOKEN` y `RELEASES_REPO` el workflow lo publica solo.)

### Qué ve el usuario
Al abrir la app, si hay una versión más nueva, sale «Actualización disponible». Si acepta, se descarga, se verifica y Android abre su pantalla de instalación (**Android siempre pide que el usuario toque «Instalar»**). La primera vez Android pide permitir «instalar apps desconocidas» para Zentrya. Terminada la instalación, hay que volver a abrir la app. «Más tarde» vuelve a preguntar a las 24 horas.

### Compilar
- Google Play (AAB): `./gradlew bundlePlayRelease` (o el workflow «Construir AAB»).
- APK con actualizador: `./gradlew assembleGithubRelease`.
