# MICELIA Collective — landing page

A single static page: `index.html`, `styles.css`, images in `img/`, and the
PDFs in `docs/`. No build step. Hosted on GitHub Pages for now.

Preview locally:

```bash
python3 -m http.server 8765
```

then open http://localhost:8765.

## Placeholders to swap

Each link to swap has a `<!-- LINK: … -->` comment just above it in `index.html`.

| What | Where it's used | Now points to | Replace with |
| --- | --- | --- | --- |
| Join form | "Únete como usuaria", "Únete a la Red", "Quiero unirme" | Empty Google Form `1fVJwl10…` | The real Google Form URL (find and replace the form URL, 3 places) |
| Study PDF | "Accede aquí" | `docs/estudio.pdf` (placeholder) | Overwrite the file with the real PDF, keeping the name |
| Scholarship PDF | "Postula a una beca" | `docs/beca.pdf` (placeholder) | Overwrite the file with the real PDF, keeping the name |
| Instagram | Footer | `#` | Instagram profile URL |
| Data policy | Footer | `#` | Data policy URL |
| Photos | Throughout | `img/*` taken from the design | Higher-res files with the same names |

The marketplace section keeps two highlighted bits from the design
(`[Otro sello]` and the AI agent sentence): they were marked as pending in
the original, so they're waiting on the client's final copy.

## Moving hosting

Any static host works (Netlify, Cloudflare Pages, S3, the client's server):
upload the folder as is. All paths are relative.
