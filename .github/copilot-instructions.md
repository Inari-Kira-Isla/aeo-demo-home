# aeo-demo-home

## Project
AEO (AI Engine Optimization) demo template for home industry with Schema.org, llms.txt, FAQ, and AI-friendly HTML markup.

## Conventions
- Use semantic HTML5 elements (header, main, footer, article, section)
- Include Schema.org JSON-LD structured data in `<script type="application/ld+json">`
- Generate llms.txt for AI crawler accessibility
- Add FAQ sections using FAQPage schema
- Use clean, minimal inline CSS or external stylesheet
- Prefer native HTML attributes over JavaScript where possible

## Naming
- Use lowercase with hyphens for file names (e.g., `home-industry.html`)
- Name Schema.org files as `schema-*.json`
- Name AI crawler files as `llms.txt`, `robots.txt`
- Use descriptive, SEO-friendly class names

## Architecture
- Single-page HTML template approach
- Embedded JSON-LD for structured data
- Separate files for llms.txt and robots.txt in root
- Minimal JavaScript dependency
- Mobile-responsive viewport meta tag

## Commands
- No build commands required — pure static HTML
- Validate HTML with W3C validator
- Test structured data with Google's Rich Results Test

## Do Not
- Do not add unnecessary JavaScript frameworks
- Do not use inline styles for everything — extract to stylesheet
- Do not skip Schema.org markup on pages
- Do not forget to include viewport meta for mobile
- Do not create dynamic server-side rendering — keep it static HTML