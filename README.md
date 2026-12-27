# Societa · societa.tmestudio.wiz.com.ar

Sitio de Societa, el servicio de constitución de sociedades (SAS, SRL y SA) de Tablado Marquez Estudio Contable.
Sitio estático (HTML + CSS, sin compilación).

- `/` – Home: planes, tasas oficiales, trámites posteriores, preguntas frecuentes y contacto por WhatsApp
- `404.html` – Página de error

Mientras está en prueba, Google **no** lo indexa (ver «Al pasar a producción»).

## Publicar en cPanel (con Git)

**Primera vez**
1. cPanel → **Dominios** → **Crear un nuevo dominio**: `societa.tmestudio.wiz.com.ar`, con raíz del documento
   `public_html/societa.tmestudio.wiz.com.ar` (desmarcar «Compartir raíz del documento»).
2. cPanel → **Git Version Control** → **Crear** → activar *Clonar un repositorio*.
   - URL: `https://github.com/diegomarquez1979-wq/societa.tmestudio.wiz.com.ar.git`
   - Ruta del repositorio: `repositories/societa` (fuera de `public_html`).
3. Crear. Después: **Administrar** → **Extraer o implementar** → **Implementar confirmación HEAD**.
4. Dominios → `societa.tmestudio.wiz.com.ar` → activar **Forzar redireccionamiento HTTPS** (cuando el certificado SSL esté emitido).

**Cada actualización**
Administrar → Extraer o implementar → **Actualizar desde remoto** y luego **Implementar confirmación HEAD**.

La carpeta de destino está en `.cpanel.yml` (`DEPLOYPATH`).

## Datos pendientes de completar

Buscá estos textos en `index.html` y reemplazalos:

- `549XXXXXXXXXX` → número de WhatsApp de Societa (formato internacional, sin + ni espacios)
- `[AÑOS]` → años de trayectoria del estudio

## Tasas oficiales

Los valores de la tabla son de referencia a diciembre de 2026 (módulo IGJ $1.500, Ley Impositiva PBA 2026).
Revisarlos cuando cambie el módulo IGJ, la Unidad Tributaria o el salario mínimo.

## Al pasar a producción

1. En `robots.txt`, reemplazá `Disallow: /` por `Allow: /`.
2. En `.htaccess`, borrá el primer bloque `<IfModule mod_headers.c>` con `X-Robots-Tag`.
3. En todos los `.html`, borrá la línea `<meta name="robots" content="noindex, nofollow">`.
4. En el sitio del estudio, el link «Societa» puede apuntar a `https://societa.tmestudio.wiz.com.ar/`
   (y `/societa/` redirigir ahí).
