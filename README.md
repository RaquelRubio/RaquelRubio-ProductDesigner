# Portfolio · Raquel Rubio

Web estática (un solo `index.html`), lista para publicar en Vercel con dominio propio.

## Qué hay en la carpeta

| Archivo | Para qué |
|---|---|
| `index.html` | La web completa: juego, Sobre mí, casos y contacto |
| `Raquel-Rubio-CV.pdf` | CV que se descarga desde los botones «Descargar CV» |
| `taulapp/*.jpg` | Capturas del caso Taulapp |
| `favicon.svg` | Icono de la pestaña |
| `og-image.png` | Imagen que sale al compartir el enlace en LinkedIn, WhatsApp, etc. |
| `vercel.json` | Ajustes de Vercel (no hace falta tocarlo) |

## 1. Subirla a GitHub

1. En github.com, crea un repositorio nuevo (por ejemplo `portfolio`). Puede ser privado.
2. En la terminal, dentro de esta carpeta:

```bash
git init
git add .
git commit -m "Portfolio"
git branch -M main
git remote add origin https://github.com/TU-USUARIO/portfolio.git
git push -u origin main
```

## 2. Publicarla en Vercel

1. En vercel.com → **Add New → Project** → importa el repositorio `portfolio`.
2. Framework Preset: **Other**. No hay que rellenar nada más.
3. **Deploy**. En un minuto tendrás una dirección tipo `portfolio-xxx.vercel.app`.

## 3. Dominio propio

1. En el proyecto de Vercel → **Settings → Domains**.
2. Busca el dominio (por ejemplo `raquelrubio.com`). Si está libre, lo puedes comprar ahí mismo y queda conectado solo.
3. Si lo compras en otro sitio (Cloudflare, Namecheap…), añádelo en ese mismo apartado y copia en tu registrador los registros DNS que te indique Vercel.
4. Añade también la versión con `www` para que redirija a la principal.

**Si tu dominio no es `raquelrubio.com`:** en `index.html`, cambia `raquelrubio.com` por tu dominio en las tres líneas del principio (`canonical`, `og:url` y `og:image`) y vuelve a subir los cambios.

## 4. Actualizar la web

Cada vez que cambiemos algo, sustituye los archivos por los nuevos y:

```bash
git add .
git commit -m "Actualizo portfolio"
git push
```

Vercel publica la nueva versión solo en un minuto.

## A tener en cuenta

- El CV lleva teléfono y email personal: en una web pública lo puede descargar cualquiera.
- Para comprobar la vista previa en LinkedIn tras publicar: linkedin.com/post-inspector.
