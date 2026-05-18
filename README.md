# Victorum

A parody landing page for a fictional SaaS that helps Roman emperors manage their empires — armies, diplomacy, festivals, and treasury, all in one place.

Built with vanilla HTML and CSS, no frameworks, no build step.

**Live site:** https://feralonsomaccari.github.io/victorum-landing-page/

![Victorum landing page screenshot](./assets/readme-image.png)

## What's inside

- Mobile-first responsive layout (CSS Grid + Flexbox)
- BEM naming, single stylesheet with a fluid type scale
- Accessibility: semantic landmarks, skip link, focus styles, `prefers-reduced-motion`
- SEO + social: Open Graph, Twitter Card, JSON-LD (`SoftwareApplication`), canonical URL
- WebP images at q=80 (≈60% smaller than the original PNG/JPG assets)
- Favicons (16/32/180)

## Run locally

```sh
git clone https://github.com/feralonsomaccari/victorum-landing-page.git
cd victorum-landing-page
npx serve
```

Then open the URL it prints (usually http://localhost:3000).

Or just open `index.html` directly in a browser — there's no build step.

## License

MIT
