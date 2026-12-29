# RigTrack v3 — PWA Instalable

Versión lista para hospedar y **instalar en tu teléfono Android o iPhone** como aplicación web progresiva (PWA), con soporte **offline-first** (`Service Worker` + `localStorage`).

## Archivos incluidos
- `index.html`: App completa (6 pantallas + Historial PDF/CSV + Termografía ΔT + Mediciones eléctricas V/A/MΩ/Ω + Escáner QR `BarcodeDetector` + sincronización REST/Webhook opcional).
- `manifest.json`: Metadatos para instalar RigTrack en la pantalla de inicio del teléfono.
- `sw.js`: Service Worker que almacena en caché la app para abrirla sin señal.
- `icon.svg`: Ícono vectorial de la aplicación.

## Cómo probarla localmente
En una terminal dentro de esta carpeta:
```bash
python3 -m http.server 8080
```
Luego abre `http://localhost:8080` en tu navegador.

## Cómo instalarla en tu teléfono (Android / iPhone)
La cámara real y los Service Workers requieren **HTTPS**. Puedes subir esta carpeta gratis a:
- **Netlify Drop** (arrastra la carpeta y te da una URL `https://...`),
- **GitHub Pages**, o
- **Vercel**.

Una vez abierta en el teléfono:
- **Android (Chrome):** Menú `⋮` → **Instalar aplicación** / **Agregar a pantalla de inicio**.
- **iPhone (Safari):** Botón **Compartir** → **Agregar a inicio**.

## Nota de seguridad
- Esta versión funciona 100% offline en el teléfono si dejas vacío el campo de URL en **Perfil → Sincronización offline / nube**.
- Si conectas una URL REST/Webhook (por ejemplo, un endpoint propio o Supabase Edge Function), usa siempre HTTPS y no expongas claves privadas dentro del código cliente.
- En áreas clasificadas con atmósfera explosiva (**Clase I, Div. 1**), utiliza únicamente teléfonos certificados **Ex / ATEX** y aplica siempre procedimientos **LOTO**.
