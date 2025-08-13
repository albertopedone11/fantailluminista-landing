# FANTAILLUMINISTA – Landing statica

Questa è la landing pubblica (HTML singolo) con logo e CTA verso l'app riservata.

## Struttura
- `index.html` – pagina unica (Tailwind via CDN)
- `logo.png` – logo della lega

### Modifica il link della CTA
Apri `index.html` e cerca `CTA_HREF` (oppure l'URL `https://app.fantailuminista.it`). Sostituiscilo con l'URL reale della tua app su Vercel, ad es.:

```html
<a href="https://fantailluminista-app.vercel.app" class="btn btn-warning">Entra nell'Area Riservata</a>
```

## Pubblicazione su GitHub
1. Vai nel repo su GitHub e clicca **Add file → Upload files**.
2. Trascina dentro `index.html` e `logo.png` (e questo README se vuoi).
3. Clicca **Commit changes**.

## Deploy su Vercel
1. Vai su Vercel → **Add New → Project**.
2. Seleziona il repo `fantailuminista-landing`.
3. **Framework Preset**: *Other*.
4. **Deploy**.

## Dominio gratis su Vercel
Dopo il deploy, in **Settings → Domains** aggiungi:
```
fantailuminista.vercel.app
```
Oppure usa quello generato automaticamente.

Buon divertimento! ⚽️
