# The Rogov Blog

Blog posts managed with Git branches, pull requests, and review.

## Workflow

1. Create a branch for a new post or revision.
2. Write and review the Markdown source in a pull request.
3. Keep the matching HTML copy in sync with the Markdown.
4. Open the HTML file in a browser and copy the rendered article into Medium using normal paste, not paste as plain text.
5. Check the title, subtitle, headings, lists, and spacing in Medium before publishing manually.

Markdown is the editable source; HTML is the formatted copy-and-paste version. Pasting raw Markdown into Medium may leave the text unformatted.

## Visuals

Each post includes at least three relevant visuals placed where they support the story. Diagrams, tables, and ASCII diagrams count; photos or decorative illustrations are not required.

Store assets in [images/](./images/). Use a short post-title prefix, a two-digit sequence, and a descriptive subject, such as `cloud-migration-01-planning-loop.png`. Keep editable `.drawio` sources next to their image exports, and reusable ASCII diagrams or text tables in `.txt` files. Keep the same prefix across revisions. Do not convert ASCII diagrams or text tables into images.

The migration post uses `cloud-migration` as its prefix:

- `01-planning-loop`: an editable draw.io diagram and PNG.
- `02-production-gap`: a native monospace comparison table with a `.txt` source.
- `03-learning-loop`: a native ASCII feedback loop with a `.txt` source.

The [draw.io skill](https://github.com/Agents365-ai/drawio-skill) creates editable technical diagrams and exports them locally. Text-based tables and ASCII diagrams do not need an image-generation service. Illustrative image generation is a separate option when a story benefits from artwork.

For draw.io PNG exports on macOS:

```sh
/Applications/draw.io.app/Contents/MacOS/draw.io -x -f png -e -s 2 -b 20 \
  -o images/cloud-migration-01-planning-loop.png \
  images/cloud-migration-01-planning-loop.drawio
```

In Medium, keep text-based visuals in code blocks to preserve alignment. Upload actual image files from `images/` manually if browser copy/paste drops a local image; do not assume a `file://` image reference is accessible to Medium. Review the title and subtitle separately from the article body.

Merging a pull request does not publish to Medium.
