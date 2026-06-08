# Laboratorios de Fluidos y Termodinámica · Compendio

Sitio estático: una página índice (`index.html`) que enlaza 12 cuadernos HTML
autocontenidos. Pensado para GitHub Pages.

## Desplegar en GitHub Pages
1. Crear un repositorio (p. ej. `labs-flutermo`) y subir TODO el contenido de
   esta carpeta a la raíz (o a `/docs`).
2. Settings → Pages → Source: `Deploy from a branch` → rama `main`, carpeta `/ (root)`.
3. La URL será `https://<usuario>.github.io/<repo>/`.

## Notas
- Los enlaces de las tarjetas son **relativos** (`lab01-elasticidad.html`, etc.),
  así que el sitio funciona sin configuración adicional.
- GitHub Pages distingue mayúsculas/minúsculas: no renombrar los archivos a
  mayúsculas o los enlaces fallarán.
- El panel de edición (◆ ed., clave `fluidos2026`) sigue disponible para
  sobrescribir un enlace con una URL de Brightspace. Esos cambios se guardan solo
  en el navegador local; los enlaces relativos son el comportamiento por defecto.
- `.nojekyll` evita que GitHub procese el sitio con Jekyll.

## Archivos
- `lab00-informe.html`
- `lab01-elasticidad.html`
- `lab02-densidades.html`
- `lab03-manometria.html`
- `lab04-flotacion.html`
- `lab05-torricelli.html`
- `lab06-stokes.html`
- `lab07-dilatacion.html`
- `lab08-equivalente.html`
- `lab09-calorimetria.html`
- `lab10-conductividad.html`
- `lab11-gasideal.html`

**Recomendación de seguridad:** cambie `EDIT_PASSWORD` en index.html; al ser un sitio público, la clave es visible en el código fuente.
