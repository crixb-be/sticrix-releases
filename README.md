<p align="center"><img src="docs/icon.png" alt="" width="96" height="96" /></p>

<h1 align="center">STICRIX · Descargas</h1>

<p align="center">Crea <strong>stickers animados con sonido</strong> para WhatsApp: extensión para el navegador, app para Android y app para iOS.</p>

<p align="center"><a href="https://github.com/crixb-be/sticrix-releases/releases/latest"><strong>⬇ Ir a la última versión</strong></a> · <a href="https://sticrix.crixb.com">Versión web</a></p>

---

| Plataforma | Descarga directa (siempre la última versión) | Archivo de la v1.2.3 |
|---|---|---|
| Chrome / Brave / Edge | [`sticrix-extension.zip`](https://github.com/crixb-be/sticrix-releases/releases/latest/download/sticrix-extension.zip) | [`sticrix-extension-v1.2.3.zip`](https://github.com/crixb-be/sticrix-releases/releases/download/v1.2.3/sticrix-extension-v1.2.3.zip) |
| Android | [`sticrix-android.apk`](https://github.com/crixb-be/sticrix-releases/releases/latest/download/sticrix-android.apk) | [`sticrix-android-v1.2.3.apk`](https://github.com/crixb-be/sticrix-releases/releases/download/v1.2.3/sticrix-android-v1.2.3.apk) |
| iOS (sideloading) | [`sticrix-ios.ipa`](https://github.com/crixb-be/sticrix-releases/releases/latest/download/sticrix-ios.ipa) | [`sticrix-ios-v1.2.3.ipa`](https://github.com/crixb-be/sticrix-releases/releases/download/v1.2.3/sticrix-ios-v1.2.3.ipa) |

Los enlaces de la columna central son **permanentes**: siempre descargan la última versión publicada, así que puedes guardarlos o compartirlos sin que caduquen. Es el mismo archivo que el de la versión actual, solo que con nombre fijo.

- Extensión: `https://github.com/crixb-be/sticrix-releases/releases/latest/download/sticrix-extension.zip`
- Android: `https://github.com/crixb-be/sticrix-releases/releases/latest/download/sticrix-android.apk`
- iOS: `https://github.com/crixb-be/sticrix-releases/releases/latest/download/sticrix-ios.ipa`

Las versiones anteriores siguen en [Releases](https://github.com/crixb-be/sticrix-releases/releases).

¿Sin instalar nada? Usa la versión web en **[sticrix.crixb.com](https://sticrix.crixb.com)**.

## Extensión para Chrome / Brave / Edge

Crea stickers y envíalos con sonido al chat abierto de **WhatsApp Web**.

1. **Descarga** `sticrix-extension-v1.2.3.zip`.
2. **Descomprímelo** en una carpeta que vayas a conservar, por ejemplo `Documentos/STICRIX-extension`. El archivo `manifest.json` debe quedar directamente dentro. No la borres ni la muevas después: el navegador carga la extensión desde ahí.
3. **Abre la página de extensiones**:

   | Navegador | Dirección | Botón para cargarla |
   |---|---|---|
   | Chrome | `chrome://extensions` | **Cargar descomprimida** |
   | Brave | `brave://extensions` | **Cargar descomprimida** |
   | Edge | `edge://extensions` | **Cargar desempaquetada** |

4. **Activa el Modo desarrollador** (arriba a la derecha en Chrome y Brave; en el panel izquierdo en Edge).
5. Pulsa **Cargar descomprimida** (o **Cargar desempaquetada**) y elige la carpeta del paso 2.
6. Fija el icono de STICRIX (🧩 → 📌), abre [WhatsApp Web](https://web.whatsapp.com), recarga la pestaña y pulsa el icono para abrir el panel lateral.

**Actualizar:** reemplaza el contenido de la misma carpeta con el ZIP nuevo, pulsa ↻ en la tarjeta de STICRIX y recarga WhatsApp Web. Tu biblioteca se conserva.

**Permisos:** `web.whatsapp.com` (enviar al chat abierto) y `api.sticrix.crixb.com` (solo para importar desde enlaces de TikTok, Instagram o YouTube).

## Android (APK)

Para teléfonos Android de 64 bits (ARM, la gran mayoría de los actuales).

1. **Descarga** `sticrix-android-v1.2.3.apk` desde el teléfono (o pásalo desde tu PC).
2. Ábrelo. Si Android lo pide, permite **Instalar apps desconocidas** para el navegador o el gestor de archivos que estés usando (*Ajustes → Aplicaciones → Acceso especial → Instalar apps desconocidas*).
3. Pulsa **Instalar**. Si Google Play Protect muestra un aviso por ser una app que no viene de Play Store, elige **Más detalles → Instalar de todos modos**.

> ⚠️ **¿Instalaste STICRIX para Android antes de la v1.0.0 del 28 de noviembre de 2026?** Esa versión estaba firmada con otra clave, así que Android no deja instalar la v1.0.0 ni las posteriores encima (verás «La app no está instalada» o «Conflicto con un paquete existente»). **Desinstala primero la versión anterior** y después instala `sticrix-android-v1.2.3.apk`. Al desinstalar se borran los packs del teléfono: si quieres conservarlos, ábrelos antes en la app y usa **Exportar .wastickers** para guardar una copia.

**Actualizar:** desde la v1.0.0, instala el APK nuevo encima; tus packs se conservan.

**Firma del APK:** está firmado con la clave de STICRIX. Huella SHA-256 del certificado (`CN=STICRIX, OU=crixb-be, C=PE`):

```
F9:E7:37:CC:37:6C:5C:97:22:39:F9:61:AB:5C:76:04:3B:20:CC:05:74:11:EC:72:6F:81:01:8D:6F:63:2F:53
```

Puedes comprobarla con `apksigner verify --print-certs sticrix-android-v1.2.3.apk` (Android SDK). Si la huella no coincide, no instales el archivo.

## iOS (IPA para sideloading)

El `.ipa` **no está firmado**: iOS solo instala apps firmadas, así que tienes que firmarlo tú con una de estas herramientas. Con una cuenta de Apple gratuita, la app caduca a los **7 días** y hay que volver a firmarla (AltStore lo hace solo si dejas AltServer abierto en tu PC).

### Opción A · Sideloadly (Windows o macOS)

1. Instala [Sideloadly](https://sideloadly.io) en tu ordenador (en Windows, también iTunes e iCloud descargados de la web de Apple).
2. Conecta el iPhone por cable y confía en el ordenador.
3. Arrastra `sticrix-ios-v1.2.3.ipa` a Sideloadly, escribe tu Apple ID y pulsa **Start**.

### Opción B · AltStore (Windows o macOS)

1. Instala [AltServer](https://altstore.io) en tu ordenador y, desde él, instala **AltStore** en el iPhone.
2. Pasa `sticrix-ios-v1.2.3.ipa` al iPhone (AirDrop, Archivos o iCloud Drive).
3. En AltStore, ve a **My Apps → +** y elige el `.ipa`.

### Opción C · ESign (directamente en el iPhone)

ESign firma la app en el propio teléfono con un certificado que debes conseguir tú. Importa el `.ipa`, fírmalo con tu certificado e instálalo. Usa solo certificados de confianza: quien controla el certificado puede revocar la app.

### Después de instalar

- En **Ajustes → General → VPN y gestión de dispositivos**, confía en tu Apple ID o certificado.
- En iOS 16 o posterior, activa **Ajustes → Privacidad y seguridad → Modo de desarrollador** y reinicia el iPhone cuando lo pida.

## ¿Encontraste un error?

Cuéntanoslo en [Informar un error](https://github.com/crixb-be/sticrix-releases/issues/new/choose) (necesitas una cuenta de GitHub, gratis) o desde **Ayuda y soporte › Informar un error** en la app y la web, que rellena la plataforma y la versión por ti.

## Aviso

STICRIX es un proyecto **no oficial** y no está afiliado a WhatsApp ni a Meta. El envío de stickers con sonido usa funciones no oficiales de WhatsApp que pueden cambiar o dejar de funcionar con cualquier actualización.

## Apoyar

STICRIX es gratis. Si te resulta útil, puedes invitarme un café en [Ko-fi](https://ko-fi.com/cristhianbillybustamante). Más proyectos en [github.com/crixb-be](https://github.com/crixb-be).

---

Hecho por Cristhian Bustamante con ayuda de inteligencia artificial (Claude Code).
