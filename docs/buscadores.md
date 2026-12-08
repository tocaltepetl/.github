# Que los buscadores encuentren los sitios

Aplica a todo proyecto de [tocaltepetl](https://github.com/tocaltepetl) que
publique una página (subdominio de `tocaltepetl.org`). Sin esto un sitio puede
pasar meses sin aparecer en Google o Bing aunque funcione bien.

## En el repo
1. **`robots.txt`** en la carpeta que se publica (p. ej. `public/`), con la
   línea `Sitemap`:
   ```
   User-agent: *
   Allow: /
   Disallow: /api/

   Sitemap: https://<sitio>.tocaltepetl.org/sitemap.xml
   ```
   Cloudflare le antepone sus comentarios de *content signals*; está bien.
2. **`sitemap.xml`** con las páginas HTML que valga la pena encontrar, con URLs
   absolutas (`https://`) del host canónico. Sin `<lastmod>` si no hay forma de
   mantenerlo al día.
3. **`<link rel="canonical" href="https://<sitio>.tocaltepetl.org/<ruta>">`**
   en cada página. Si hay `og:url`, que diga lo mismo. Si el sitio tiene dos
   dominios (p. ej. uno anterior), el canónico es siempre el principal.
4. **Fuera del índice:** APIs, páginas de prueba o de depuración y la página
   404 no van en el sitemap; las rutas que no deben rastrearse van como
   `Disallow` en `robots.txt`. Nunca `noindex` en las páginas públicas.
5. **README y `docs/decisiones.md`:** el enlace al sitio y una entrada breve.

## En GitHub
- Campo **Website** del repo (About → ⚙) con la URL del sitio.
- Enlace al sitio nuevo en la portada [tocaltepetl.org](https://tocaltepetl.org)
  (repo [`portada`](https://github.com/tocaltepetl/portada)) y en el
  [perfil de la organización](../profile/README.md).

## Tras desplegar
```sh
curl -s https://<sitio>.tocaltepetl.org/robots.txt | grep Sitemap
curl -s -o /dev/null -w '%{http_code}\n' https://<sitio>.tocaltepetl.org/sitemap.xml   # 200
curl -s https://<sitio>.tocaltepetl.org/ | grep canonical
```

## Google Search Console y Bing Webmaster Tools
Hay **una sola propiedad de dominio `tocaltepetl.org`** en cada uno,
verificada con un registro TXT en el DNS de Cloudflare. Cubre todos los
subdominios: un sitio nuevo **no** necesita verificarse aparte. Lo que sí hay
que hacer, con la cuenta del mantenedor:
- **Enviar el sitemap** del subdominio nuevo en esa propiedad
  (Search Console → Sitemaps; Bing → Sitemaps).
- Opcional: pedir la indexación de la portada del sitio (Search Console →
  Inspección de URLs).

No borres el registro TXT de verificación al cambiar el DNS.
