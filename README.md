# STAINLESS ABEE — Netlify Portfolio

A responsive, static portfolio website for creative media production.

## Deploy to Netlify
1. Extract `stainless-abee-portfolio.zip`.
2. Open https://app.netlify.com/drop
3. Drag the extracted `stainless-abee-portfolio` folder onto the Netlify Drop page.
4. Netlify will publish the site and provide a public URL. You can change the site name in Netlify's site settings.

## Before publishing: add your real portfolio images
The six gallery panels are intentional placeholders; they are not real client work.
1. Put your optimized images in the `assets` folder (for example `portrait-01.jpg`).
2. In `index.html`, find each `work-image` element and add an image tag inside it, e.g.
   `<img class="portfolio-photo" src="assets/portrait-01.jpg" alt="Studio portrait by Stainless Abee">`
3. Add this CSS rule to `styles.css`:
   `.portfolio-photo { position:absolute; inset:0; width:100%; height:100%; object-fit:cover; }`
4. Remove the `sample-label` and `art-caption` elements from that gallery item when you add a real image.
5. For video work, upload a compressed MP4 to `assets` and replace a film placeholder with a `<video controls playsinline poster="assets/video-cover.jpg"><source src="assets/project.mp4" type="video/mp4"></video>` element. Add matching sizing CSS.

## Details already configured
- Name: STAINLESS ABEE
- Location: Owerri, Imo State, Nigeria
- Email: ironsisolomon@gmail.com
- WhatsApp: +234 703 059 6509
- Instagram: @stainless_abee
- TikTok: @stainless_abee

Check all contact details and social handles before going live. The site uses Google Fonts; it falls back to system fonts if Google Fonts are unavailable.
