# DreamPix AI — AI Photo Generator & Editor Website

This is a responsive website package intended for public visitors who find DreamPix AI through Google/Chrome, open it on a phone or computer, create an image, edit an uploaded photo, preview and download the result.

## Visitor features
- Responsive mobile and desktop layout
- Inspiration cards with editable prompt text
- Text-to-image generation
- Upload PNG/JPEG/WebP and ask AI to edit it
- Visual style and image ratio controls
- Preview and download generated PNG
- Local “My saved gallery” stored in the visitor's current browser/device
- Simple how-to section and FAQ
- SEO title, description, Open Graph metadata, robots.txt and sitemap.xml

## Important: this package is not yet a public live website
The code is prepared, but it must be deployed to a Node.js host, configured with a valid API key, tested, and connected to a domain before public visitors can use it. A domain and hosting may cost money. AI image requests consume API credits; the owner should set a budget, rate limits, and any visitor usage/payment rules before launch.

## Run locally
1. Install Node.js 20 or newer.
2. Extract the ZIP and open the `dreampix_ai_full` folder.
3. Run `npm install`.
4. Copy `.env.example` to `.env`.
5. Put your API key in `.env` privately as `OPENAI_API_KEY=...`. Never put it in public HTML, GitHub, or send it in chat.
6. Run `npm start`.
7. Open `http://localhost:3000`.
8. Check `http://localhost:3000/api/health` — it should show `ok: true` and `configured: true` once the server key is set.

## Publish online
Deploy this Node.js project to a host that supports Node.js. Add these server environment variables in the hosting dashboard (not in public frontend code):
- `OPENAI_API_KEY` — private API key
- `IMAGE_MODEL=gpt-image-2.6-flare` — fast everyday image generation/editing model; confirm availability for your API account
- `IMAGE_QUALITY=medium`
- `PORT` — normally supplied by the host

Official OpenAI image API guide: https://developers.openai.com/api/docs/guides/image-generation

## Add your real domain and Google Search
After deploying:
1. Replace `https://YOUR-DOMAIN-HERE/` in `public/index.html` canonical tag, `public/robots.txt`, and `public/sitemap.xml` with the exact HTTPS domain.
2. Confirm the website opens over HTTPS and the generation/edit API works.
3. Add the domain to Google Search Console and verify ownership using the verification method Google gives you.
4. Submit `/sitemap.xml` and request indexing for the homepage.
5. Indexing and ranking are controlled by Google and are not instant or guaranteed. Chrome is a browser; the website becomes searchable through Google Search (or another search engine) after crawling/indexing.

## Before public launch checklist
- Test image generation and upload editing on phone and desktop.
- Keep the API key secret.
- Set budget alerts and abuse/rate limits; a public visitor could otherwise run up API costs.
- Add real Privacy Policy, Terms, support contact, and age-appropriate use/safety rules before collecting user uploads or charging visitors.
- Decide whether image generation is paid, free with limits, or invite-only; do not advertise free generation unless you fund it.
- Sample inspiration photos are externally hosted demo images; replace them with images you own/license if desired.
