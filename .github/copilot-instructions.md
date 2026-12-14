# Blog authoring

- Include at least three distinct, story-relevant visuals in every post. Diagrams, comparison tables, and ASCII diagrams count; do not add decorative filler just to reach three.
- Place each visual beside the passage it explains. Give images descriptive alt text and all visuals useful captions.
- Store assets in `images/`. Prefix every asset filename with a short, stable, lowercase kebab-case version of the post title, followed by its sequence and subject: `cloud-migration-01-planning-loop.png`.
- Keep editable `.drawio` sources beside their image exports with the same basename. Store reusable ASCII diagrams and text tables as `.txt` files.
- Prefer native tables or fenced monospace diagrams when they explain the point better than an illustration. Keep ASCII diagrams and text tables as text; do not convert them to PNG or other image formats. Use Medium code blocks to preserve alignment.
- Keep the Markdown source, rendered HTML, and image exports consistent. Preserve paragraph text unless the requested edit changes it.
- Use the draw.io skill for editable technical diagrams when available. Use image generation for illustrative artwork when requested, not for precise labels, tables, or technical facts.
- Never invent metrics, infrastructure details, or customer experiences for a visual. Mark conceptual examples as such.
- Local image references in HTML may not survive pasting into Medium. Explain which PNGs to upload manually and verify the draft before publishing. Do not publish without explicit approval.
