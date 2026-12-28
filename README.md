# Landing — Acta Tecnológica Federal v0.1 (Tucumán / UTN-FRT)

Landing page mobile-first, costo $0, conectada a Google Sheets + Google Apps Script con entrega inmediata en pantalla y motor de referidos por WhatsApp (`?ref=CODIGO`).

## Archivos incluidos
- `index.html`: Landing completa (Hero, 3 ejes, Libro de Actas Abierto + Modal, Formulario con normalización de WhatsApp argentino y Pantalla de Gracias con referidos).
- `Code.gs`: Código del backend para pegar en **Extensiones > Apps Script** dentro de tu Google Sheet.

## Configuración rápida
1. Abrí tu Google Sheet **Base de Registros — Acta Tecnológica Federal v0.1**.
2. Pegá `Code.gs` en **Extensiones > Apps Script** e implementalo como **Aplicación web** (Ejecutar como: *Yo* / Quién tiene acceso: *Cualquier persona*).
3. Copiá la URL terminada en `/exec` y pegala en `CONFIG.APPS_SCRIPT_URL` dentro de `index.html`.
4. Editá las variables del bloque `CONFIG` en `index.html` (`MOVEMENT_NAME`, `GENTILICIO_BASE`, `GENTILICIO_ACCION`, `ALIAS_PREFIX`, `DOMAIN_URL`, `KIT_URL`, `ACTA_TEXT`) y actualizá la pestaña `Config` del Sheet para que el prefijo coincida.
5. Subí `index.html` a GitHub y activá **Settings > Pages**.

## Prueba rápida local (sin backend)
Abrí `index.html?demo=1&ref=PF-1` en tu navegador para previsualizar el flujo completo y la pantalla de gracias.
