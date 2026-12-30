# Movimiento Ingenio — Landing & Acta del Ingenio v0.1

Landing page mobile-first, costo $0, conectada a Google Sheets + Google Apps Script con entrega inmediata del Kit de Bienvenida y motor de referidos (`?ref=CODIGO`).

## Estructura del repositorio
- `index.html`: Landing completa de **Movimiento Ingenio** (Hero, 3 ejes, **Acta del Ingenio — Libro abierto** + Modal, Formulario con selección de canal WhatsApp/Email y Pantalla de Gracias con referidos).
- `assets/logo-ingenio.png`: Logotipo transparente optimizado para el header sobre fondo oscuro.
- `assets/favicon-ingenio.png`: Sello circular de la chimenea para favicon y footer.
- `assets/og-ingenio.png`: Imagen Open Graph (`1200x630`) para vista previa en WhatsApp y redes.
- `Code.gs`: Backend de referencia para **Extensiones > Apps Script** en la planilla `Base de Registros — Movimiento Ingenio v0.1`.

## Configuración rápida
1. Abrí `index.html` y completá `CONFIG.APPS_SCRIPT_URL` y `CONFIG.KIT_URL`.
2. Si el repositorio se llama distinto a `movimiento-ingenio`, actualizá la URL de `og:image` y `twitter:image` en el `<head>` de `index.html`.
3. Subí `index.html`, `README.md` y la carpeta `assets/` a GitHub y verificá **Settings > Pages**.

## Prueba rápida local (sin backend)
Abrí `index.html?demo=1&ref=ING-1` en tu navegador para previsualizar el flujo completo y la pantalla de gracias.
