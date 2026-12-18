# Wyrl.in website

A static, one-page website for Wyrl, an independent creative and communications collective based in Chennai.

It needs no build step. Serve the folder as it is, with `index.html` at the root.

## Hosting

- **Netlify:** use "Import from Git", pick this repo, leave the build command empty and set the publish directory to `/`.
- **Cloudflare Pages or Vercel:** set the framework to "None" and the output directory to `/`.
- **GitHub Pages:** go to Settings → Pages → Deploy from branch `main`, folder `/ (root)`.

Then point `wyrl.in` and `www.wyrl.in` to the host with the DNS records it gives you.

## Notes

- The enquiry form opens the visitor's email app, with the brief addressed to dm@wyrl.in. A host form service (for example Netlify Forms or Formspree) can send briefs straight to the inbox instead.
- Fonts load from Google Fonts. Everything else lives in `img/`.
