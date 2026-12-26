# Vaivén para Android

Aplicación de [Vaivén](https://vaiven-topaz.vercel.app), un reproductor de música con YouTube, Audius y archivos propios.

**[Descargar el APK](https://github.com/Hernanlen/vaiven-android/releases/latest/download/vaiven.apk)**

## Instalarla
1. Abre el enlace de descarga en tu teléfono.
2. Abre el archivo descargado. Android avisa de que no viene de Play Store y pide permiso para instalarla desde el navegador.
3. Acepta solo si la descargaste de esta página.

Necesita Android 7 o posterior, internet y Chrome u otro navegador compatible.

## Cómo funciona
La app abre la página publicada a pantalla completa con el navegador del teléfono ([Trusted Web Activity](https://developer.chrome.com/docs/android/trusted-web-activity)). Por eso los cambios de la página llegan solos y no hace falta otro APK. No tiene permisos aparte del acceso a internet.

- Los videos usan el reproductor oficial de YouTube y se detienen al apagar la pantalla.
- Tus favoritas y listas se guardan en el navegador del teléfono.
- Privacidad: https://vaiven-topaz.vercel.app/privacidad.html

El código de la página está en [vaiven](https://github.com/Hernanlen/vaiven).

## Compilarla
Hace falta Java 21 y las herramientas de Android 36, con `ANDROID_HOME` apuntando a su carpeta:

```
./gradlew assembleRelease
```

El APK queda en `app/build/outputs/apk/release/`.

La firma no está en el repositorio. Gradle la busca en `../vaiven-android-firma/firma.properties`; sin ella, el APK sale sin firmar. Con otra firma u otra dirección hay que cambiar también `/.well-known/assetlinks.json` en la página, o la app mostrará la barra del navegador.

Para publicar una versión nueva, sube `versionCode` y `versionName` en `app/build.gradle.kts`.

## Créditos
[Android Browser Helper](https://github.com/GoogleChrome/android-browser-helper) y AndroidX, de Google, con licencia Apache 2.0. El icono está hecho para este proyecto.

YouTube, Google y Audius no hacen ni avalan Vaivén.
