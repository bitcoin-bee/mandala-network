# Mandala Network website, December 2026

This is a static site with no build step and no framework. Vercel, Netlify or any static host serves the files as they are.

## Files

- `index.html` is the homepage.
- `brand-kit/index.html` is the brand kit, which is unlisted and not indexed.
- `assets/css/site.css` holds every style, with the design tokens at the top.
- `assets/js/site.js` runs the mobile menu, the scroll reveal and the footer year, with no dependencies.
- `assets/fonts/` holds self-hosted Newsreader and Inter, so no visitor data goes to Google.
- `assets/logo/` holds the Mandala Network logo family as clean vectors: primary and horizontal lockups and the mark, each for light and dark grounds.
- `assets/partners/` holds vector redraws of the partner logos for dark grounds.
- The hero has no photograph. It carries one even garnet wash rising from the right edge, `assets/img/hero-wash.jpg`, rendered with a fine dither so it never bands. The horse photograph is kept as `assets/img/horse-hero.jpg` in case it returns, and `.vercelignore` keeps it and this README off the live site.
- `robots.txt`, `sitemap.xml` and `404.html` are in place. `assets/img/og.jpg` is the image shown when the link is shared.
- `assets/img/photos/` holds the four supporting photographs from Pexels, used under the Pexels licence (see Credits).
- `favicon.svg` is the mark on Jet.
- `vercel.json` sets clean URLs, long caching for assets and basic security headers.

## Deploying

This is a static site with no build step. Deploy the folder as it is, for example with Claude Code.

1. From this folder, run `npx vercel deploy` and answer: scope **Mandala Network's projects**, link to existing project **no**, project name **mandala-network-site**, code directory **./**, modify settings **no**. Vercel treats it as framework "Other" with no build command.
2. Open the preview URL and check the hero, the partner band, the Gulf report cover (it lifts on hover), the market cards, the region photos, the footer, `/brand-kit`, `/robots.txt`, `/sitemap.xml`, and a made-up address such as `/test`, which should show the 404 page.
3. Run `npx vercel deploy --prod`.
4. In the project's Domains settings, add `mandalanetwork.xyz` and `www.mandalanetwork.xyz`, with `www` redirecting to the apex. The domain is already verified in the Mandala Network team, and every canonical URL uses `https://mandalanetwork.xyz/`.
5. Do not add a framework or build command. Keep `vercel.json`, which sets clean URLs and caching, and `.vercelignore`, which keeps this README and the unused horse photograph off the live site.

## Before launch

1. Confirm the rights to the mandala mark. The original Canva file embeds a complete third-party illustration signed by Rina Deshpande (@RinaThePoet, 2021) with a Yoga Journal badge, and the mark is cropped from it. The vector files in `assets/logo/` contain the mark only, but the shape itself still needs clearing or redrawing as an original.
2. Name the partner shown as `partner-s.svg` and update its alt text in `index.html`, in both copies of the logo list.
3. Replace the partner redraws with each organisation's official logo files when they arrive.
4. The horse is off the page for now. If it returns, use a licensed high-resolution photograph rather than the current file, which is a 2x upscale of a small web image.
5. The leadership section is off the page for now. Add it back between the market section and the closing call when the founder content is ready, and add an About link to the header.
6. Confirm every factual line before launch.
7. Add a legal notice and a privacy notice, then link them from the footer. The links were removed for launch because the pages do not exist yet.
9. Point the "Plan an experience with us" button at a Tally form if you want enquiries to arrive as structured answers. It currently opens the booking calendar.
10. The Gulf report sits under Editorial Intelligence. Its "Request the report" button points to the Lemur Labs edition page (lemurlabs.net/editions/gulf-tokenisation-opportunity). Change the link in `index.html` if the report moves to a direct download or a request form.
11. Refresh the market readout cards when the Reserve Bank of India, the Central Bank of the UAE or the Dubai Land Department release new figures. Each headline figure sits in a `data-count` attribute in `index.html`, the bar widths sit in the `--w` values beside them, and the India line is a short list of points in the same file.
8. Replace the photographs in `assets/img/photos/` with full-resolution downloads from the Pexels pages listed under Credits. The current files are 800 and 1200 pixels wide.

## Adding case studies later

When a client approves a case study, add a section after the capabilities using the Stellar case card pattern: the client's logo, one sentence on the mandate, one disclosed figure, and the figure's date and source. Do not publish empty case study cards.

## Credits

The supporting photographs are free to use under the Pexels licence, and attribution is not required.

- South Asia: carved sandstone balconies in Rajasthan, by Fahad Puthawala, supplied by Mandala Network. https://www.pexels.com/photo/41349256/
- The Gulf: the Doha skyline at dusk, by Abdelghani Sad djaballah. https://www.pexels.com/photo/35413462/
- Francophone markets: Monaco at twilight. https://www.pexels.com/photo/39103128/
- Experiential Intelligence: a palace dining room in black and white, by Melvyn Grolla, supplied by Mandala Network. https://www.pexels.com/photo/27042849/

