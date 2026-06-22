# bnod-templates

Canonical store for [BNOD](https://bnod.app) browser-workflow templates.

- **`templates/index.json`** — catalog (slug, title, description, category, tags, blocks, URL patterns) for the landing-site gallery and extension sidepanel template picker.
- **`templates/<slug>.json`** — full workflow JSON per template, importable in BNOD's editor.

## Consumers

- **`bnod.app` landing site** — pulled at build time into `/templates/<slug>` SEO pages.
- **BNOD Chrome extension** — bundled at build time into the extension `public/templates/` directory for the in-app gallery.

## Adding a template

1. Build a workflow in BNOD's editor.
2. **Export → JSON** from the editor's Settings tab.
3. Drop the JSON into `templates/<slug>.json` (kebab-case slug).
4. Add a matching entry to `templates/index.json` with metadata:
   ```json
   {
     "slug": "your-slug",
     "title": "Short, action-oriented title",
     "description": "1–2 sentence what-it-does explanation.",
     "category": "scraping | forms | tabs | data | automation | ai",
     "author": "bnod",
     "updatedAt": 0,
     "tags": ["..."],
     "blockTypes": ["manual_trigger", "..."],
     "appliesToUrls": ["https://example.com/*"]
   }
   ```
5. Commit + push. Landing site re-fetches on next Vercel build. Extension picks up on next release.

## License

Same as BNOD — to be finalised. Templates are themselves automations of public sites and APIs; please ensure your additions respect those sites' terms of use.
