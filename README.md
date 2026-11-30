# Vickol Lab — sitio (v2)

Sitio estático para GitHub Pages con dominio propio (vickol.com.ar).

## Qué subir
Todo el contenido de esta carpeta, manteniendo la estructura, en la RAÍZ del repo:
- index.html (herramientas para equipos comerciales)
- tarifario.html
- lab.html (juegos y relatos)
- assets/ (incluye assets/demos/ con las capturas de cada herramienta)
- tools/ (6 demos)
- robots.txt, sitemap.xml, CNAME, app-ads.txt (AdMob: no borrar)

## Dominio
- CNAME ya contiene vickol.com.ar. Canonical, og:url, sitemap y robots ya apuntan ahí.
- En el proveedor del dominio: registros A a las IP de GitHub Pages y CNAME de www a vickolc.github.io.
- En GitHub > Settings > Pages: activar Enforce HTTPS.

## Formulario
El formulario del tarifario usa FormSubmit con victoria.coria@live.com. La primera vez que alguien
envíe desde el sitio publicado llega un mail de activación: clic una vez y listo.

## Si cambian las demos
Volver a sacar las capturas (390x780, sin la franja "Plantilla de demostración") y reemplazar
los .webp de assets/demos/.

## Página Express (express.html)
- Cuando alguien envía un pedido, te llega por mail (FormSubmit, mismo mail del tarifario).
- Links de pago: abrí express.html, buscá "EDITAR: tus links de pago" y pegá tus links de
  Mercado Pago y PayPal para 1 herramienta (US$69) y para el pack de 3 (US$149).
  Mientras estén vacíos, la página le dice al cliente que el link de pago le llega por mail en menos de 24 h.
