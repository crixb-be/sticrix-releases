<p align="center"><img src="docs/icon.png" alt="" width="96" height="96" /></p>

<h1 align="center">STICRIX · Stickers con sonido</h1>

<p align="center">Extensión para <strong>Chrome, Brave y Edge</strong> que crea stickers animados con sonido y los envía al chat abierto de <strong>WhatsApp Web</strong>.</p>

<p align="center"><a href="https://github.com/crixb-be/sticrix-extension/releases/latest"><strong>⬇ Descargar la última versión</strong></a></p>

---

## Qué hace

- Crea stickers desde un **video**, una **imagen + audio** o un **video/GIF + audio**, con recorte del tramo, encuadre y texto.
- **Desde enlace**: importa el video o el audio de un enlace de TikTok, Instagram o YouTube.
- Calcula el peso de cada opción para que el sticker quepa en los límites de WhatsApp.
- Guarda tus stickers en una **biblioteca** por packs, con copias de seguridad `.wastickers`.
- Envía el sticker con sonido al chat que tengas abierto en WhatsApp Web.

Los stickers se procesan **en tu navegador**: tus archivos no se suben a ningún servidor de STICRIX. Solo la importación desde enlaces usa la API de STICRIX para descargar el video o el audio.

## Instalación en Chrome / Brave / Edge

1. **Descarga** `sticrix-extension-v0.1.0.zip` desde [Releases](https://github.com/crixb-be/sticrix-extension/releases/latest), en la sección *Assets* ([descarga directa](https://github.com/crixb-be/sticrix-extension/releases/download/v0.1.0/sticrix-extension-v0.1.0.zip)).
2. **Descomprime** el ZIP en una carpeta que vayas a conservar, por ejemplo `Documentos/STICRIX-extension`. El archivo `manifest.json` debe quedar directamente dentro de esa carpeta. No la borres ni la muevas después: el navegador carga la extensión desde ahí.
3. **Abre la página de extensiones** de tu navegador:

   | Navegador | Dirección | Botón para cargarla |
   |---|---|---|
   | Chrome | `chrome://extensions` | **Cargar descomprimida** |
   | Brave | `brave://extensions` | **Cargar descomprimida** |
   | Edge | `edge://extensions` | **Cargar desempaquetada** |

4. **Activa el Modo desarrollador**: el interruptor está arriba a la derecha en Chrome y Brave, y en el panel izquierdo en Edge.
5. Pulsa **Cargar descomprimida** (o **Cargar desempaquetada** en Edge) y selecciona la carpeta del paso 2.
6. Fija el icono de STICRIX en la barra (menú de extensiones 🧩 → 📌), abre [WhatsApp Web](https://web.whatsapp.com) (recarga la pestaña si ya estaba abierta) y pulsa el icono para abrir el panel lateral.

### Actualizar a una versión nueva

Descarga el ZIP nuevo, reemplaza el contenido de la misma carpeta, pulsa ↻ en la tarjeta de STICRIX de la página de extensiones y recarga WhatsApp Web. Tu biblioteca se conserva.

## Permisos

| Permiso | Para qué |
|---|---|
| `web.whatsapp.com` | Enviar el sticker al chat abierto. |
| `api.sticrix.crixb.com` | Solo para importar desde enlaces de TikTok, Instagram o YouTube. |
| Almacenamiento | Guardar tu biblioteca y tus preferencias en el navegador. |

## Aviso

STICRIX es una extensión **no oficial** y no está afiliada a WhatsApp ni a Meta. Usa funciones internas de WhatsApp Web que pueden cambiar o dejar de funcionar con cualquier actualización. Al no venir de la Chrome Web Store, el navegador puede recordarte al iniciar que tienes extensiones en modo desarrollador; es normal.

## Apoyar

STICRIX es gratis. Si te resulta útil, puedes invitarme un café en [Ko-fi](https://ko-fi.com/cristhianbillybustamante). Más proyectos en [github.com/crixb-be](https://github.com/crixb-be).

---

Hecho por Cristhian Bustamante con ayuda de inteligencia artificial (Claude Code).
