# Simon Raj: AI in Education portfolio

The source for my portfolio site at <https://simonraj79.github.io>.

It is a single static page, `index.html`. There is no build step and nothing to install. GitHub Pages serves the files in this repository as they are.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole page: layout, styles and the list of projects |
| `media/` | Screenshots shown on the project cards, and the image used in link previews |
| `404.html` | The page shown for a wrong address |
| `favicon.svg` | The small icon in the browser tab |
| `robots.txt`, `sitemap.xml` | Tell search engines where the page is |
| `.nojekyll` | Tells GitHub Pages to serve the files without processing them |

## Editing the projects

The projects sit in one list, `PROJECTS`, in the `EDIT HERE` block near the bottom of `index.html`. Each entry has a title, a one-line statement of the learning problem, a paragraph on the learning science, a paragraph on how it is built, a list of skills, and optional links.

The section "How a change reaches the live site" is plain HTML further up the same file, under `id="pipeline"`. It describes the pipeline on the AI Apps project. Edit the words there directly.

To add a video walkthrough:

1. Upload the video to YouTube (Unlisted or Public) or to Loom.
2. Copy the id from the link. For `https://youtu.be/AbCdEfGhIjK` the id is `AbCdEfGhIjK`. For `https://www.loom.com/share/0123abcd` the id is `0123abcd`.
3. Set `video: "AbCdEfGhIjK"` for YouTube, or `loom: "0123abcd"` for Loom, on that project.
4. Optional: save a still frame as `media/<project>.jpg` (1280 by 720) and set `poster` to that path.

The video loads only when a visitor presses play.

## Previewing

Open `index.html` in a browser, or run a local server in this folder:

```
python -m http.server 8000
```

Then open <http://localhost:8000/?public> to see the page as visitors see it.
