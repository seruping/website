# SeruPing landing page

Static landing page for SeruPing, messaging automation for Singapore SMEs.

> **This repo is public** (GitHub mirror `seruping/website`, required for Netlify's free
> plan to build it). Never commit secrets, tokens or private notes here.

Source of truth is Forgejo `Seruping/website`; every push is mirrored to GitHub, and
Netlify deploys `main` from there.

## Layout

- `public/`: everything Netlify publishes (`index.html`, `thanks.html`, icons, `og-image.png`)
- `public/assets/styles.css`: **generated** Tailwind CSS, committed so Netlify needs no build step
- `src/input.css` + `tailwind.config.js`: Tailwind source

## Editing styles

After changing classes in any HTML file, rebuild the CSS and commit it:

```sh
npm install
npm run build      # or `npm run dev` to rebuild on save
```

No Node? Use the [Tailwind v3.4.16 standalone CLI](https://github.com/tailwindlabs/tailwindcss/releases/tag/v3.4.16):

```sh
./tailwindcss -i src/input.css -o public/assets/styles.css --minify
```

If a new class doesn't show up on the page, you forgot to rebuild.

## Deploying (Netlify)

1. New site → import this repo (or drag the `public/` folder onto app.netlify.com/drop).
2. `netlify.toml` sets the publish folder to `public`, so no build settings are needed.
3. Site configuration → Forms → **enable form detection**, then redeploy.
4. Forms → Form notifications → add an email notification for the `quote` form.
5. Domain management → add `seruping.com` as the primary domain.

## Quote form

Submissions go to Netlify Forms (form name `quote`) and the visitor lands on `/thanks.html`.
`company_website` is a hidden spam trap; Netlify drops submissions that fill it in.
