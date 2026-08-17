DAVID COMPUTER — WORLD ERP WEBSITE

Includes:
- Premium global homepage
- Platform, Solutions, Security, Contact pages
- Privacy, Terms, Refund pages
- Responsive UI
- D1 enquiry form API
- UTM lead capture
- SEO canonical/meta
- robots.txt + sitemap.xml
- security headers
- Wrangler config
- D1 migration

Deploy from this folder:
npx wrangler deploy

Health:
https://davidcomputer.online/api/health

Check leads:
npx wrangler d1 execute davidcomputer-leads --remote --command "SELECT * FROM enquiries ORDER BY id DESC LIMIT 10;"

Important:
- Do not invent customer logos, testimonials, pricing, certifications or guarantees.
- Add only a verified WhatsApp number before enabling direct WhatsApp.
- Connect Google Search Console, Bing Webmaster Tools, GA4, Microsoft Clarity and Cloudflare Web Analytics separately.
