# Lista de Compra – Deploy en Vercel

## Estructura
- `index.html` — App completa (HTML + CSS + JS).
- `vercel.json` — Config mínima para servir `index.html` en todas las rutas (ideal si más adelante haces SPA).

## Despliegue rápido (CLI)
1. Instala la CLI:
   ```bash
   npm i -g vercel
   ```
2. Inicia sesión:
   ```bash
   vercel login
   ```
3. Despliega en producción:
   ```bash
   vercel deploy --prod
   ```

## Despliegue desde el dashboard
1. Crea un nuevo proyecto en https://vercel.com/import.
2. Sube estos archivos tal cual o conecta tu repo (con `index.html` en la raíz).
3. Listo. Vercel detecta sitio estático.

> La app no necesita build ni server; es 100% estática. Usa `localStorage` con la clave `shopping.multi.v2`.
