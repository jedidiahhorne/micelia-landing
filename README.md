# MICELIA Collective — landing page

A single static page: `index.html`, `styles.css`, images in `img/`, and the
PDFs in `docs/`. No build step. Hosted on GitHub Pages for now.

Preview locally:

```bash
python3 -m http.server 8765
```

then open http://localhost:8765.

## Links and files

Each link has a `<!-- LINK: … -->` comment just above it in `index.html`.

| What | Where it's used | Points to |
| --- | --- | --- |
| Join form | "Únete como usuaria", "Únete a la Red", "Quiero unirme" | `https://forms.gle/zk1Djorbyr3Mafjd8` (3 places) |
| Study PDF | "Accede aquí" | `docs/estudio.pdf` (the MICELIA report) |
| Scholarship PDF | "Postula a una beca" | `docs/beca.pdf` (Hystelica–MICELIA scholarship call) |
| Donations | "Donar" (top of the hero) | `#` for now. Replace with the GoFundMe URL and add `target="_blank" rel="noopener"` |
| Data policy PDF | Footer, "Política de tratamiento de datos" | `docs/politica-datos.pdf` |

To update a PDF, overwrite the file and keep its name.

## Editing styles

GitHub Pages lets browsers cache `styles.css` for 10 minutes. After changing
it, bump the number in `styles.css?v=…` in `index.html` so visitors get the
new file straight away.

## Moving hosting

Any static host works (Netlify, Cloudflare Pages, S3, the client's server):
upload the folder as is. All paths are relative.
