# aeo-demo-home

## Overview
A demonstration template designed for the "Home" industry, focusing on AI Engine Optimization (AEO). It showcases how to implement Schema.org structured data, generate `llms.txt` for AI discovery, and use semantic HTML to create an AI-friendly web presence.

## Tech Stack
*   **Core:** HTML5
*   **Optimization:** JSON-LD (Schema.org), llms.txt
*   **Styling:** CSS3 (Standard/Responsive)
*   **Scripting:** Vanilla JavaScript (Minimal)

## Architecture
*   `index.html`: Main entry point with AEO markup.
*   `llms.txt`: Text file describing the site for Large Language Models (LLMs) and AI agents.
*   `faq.html`: Dedicated FAQ page using Schema.org Q&A markup.
*   **Structure:** Semantic HTML5 (`<header>`, `<main>`, `<article>`, `<footer>`, `<address>`) to ensure accessibility and clear content hierarchy.

## Commands
Since this is a static HTML template, no build process is required.
*   **Preview:** Open `index.html` directly in a browser.
*   **Local Server:** Use a simple server to test (e.g., via VS Code Live Server or Python).
  ```bash
  python3 -m http.server
  ```

## Coding Style
*   **Semantic HTML:** Use appropriate HTML5 tags for content structure (e.g., use `<time>` for dates, `<address>` for contact info).
*   **Structured Data:** All new components must include valid JSON-LD Schema.org markup.
*   **AI Accessibility:** Ensure content is readable by both humans and bots; avoid blocking AI agents in `robots.txt`.

## Important Rules
*   **Schema Compliance:** Do not remove or invalidate the JSON-LD scripts. They are critical for AEO.
*   **Text Content:** Maintain high-quality, readable text content in `llms.txt` to improve AI understanding.
*   **No Blockers:** Ensure `robots.txt` allows crawling of essential content pages.