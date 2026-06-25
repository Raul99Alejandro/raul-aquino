# Tarjeta digital — Ing. Raúl Aquino

Landing de una sola pantalla con código QR a WhatsApp, pensada para ferias y eventos.
**IA y software de nivel industrial para minería e industria** — de los sensores en planta
al modelo predictivo en producción.

- Página autocontenida en un solo `index.html` (funciona **offline**, sin dependencias de red).
- Fuentes (Archivo + Inter) y QR embebidos. Bilingüe ES/EN.
- El QR y el botón apuntan al mismo enlace de WhatsApp con mensaje pre-llenado.

## Editar el contacto
El número y el mensaje se generan en `scratchpad/genqr.js` (constantes `phone` y `msg`).
México: formato internacional sin `+`. Si el chat no abre, probar con `521` en vez de `52`.
