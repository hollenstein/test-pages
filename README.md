# hollenstein.github.io

Personal website, built with [Zensical](https://zensical.org) and published to <https://hollenstein.github.io/> via GitHub Pages.

## Preview locally

Requires [uv](https://docs.astral.sh/uv/).

```sh
uv run zensical serve      # live preview at http://localhost:8000
uv run zensical build      # static build into site/
```

## Editing content

All pages are Markdown files in `docs/`:

| File                    | Page                                   |
| ----------------------- | -------------------------------------- |
| `docs/index.md`         | Landing page                           |
| `docs/work.md`          | Work                                   |
| `docs/publications.md`  | Publications                           |
| `docs/talks.md`         | Talks & posters (put PDFs in `docs/assets/`) |
| `docs/notes/index.md`   | Notes (add one `.md` file per note)    |
| `docs/community.md`     | Hackathons, workshops, teaching        |

Open TODOs are marked with `TODO` (`grep -rn TODO docs zensical.toml`).

The landing page, Work, Publications and Talks are lists of rows, edited as YAML in the page's front matter, one row per line:

```yaml
- { year: "2024", tag: Software, title: msreport, text: "One line of description", url: "https://github.com/hollenstein/msreport" }
- { year: "2024", title: "Paper title", journal: "Journal", part: "One line on my part", url: "https://doi.org/…" }
```

A row shows either `journal` and `part`, or an optional `tag` and `text`. Without a real `url` (empty or `"TODO"`) the title isn't a link. Quote values that contain a colon, comma or brace.

- **Landing page**: `tagline`, `intro`, `current`, `work` and `publications` in `docs/index.md`.
- **Work, Publications, Talks**: `groups` in the page; each group has `items` and an optional `label`.
- **Photo**: `docs/assets/images/profile-picture.jpg` (currently a copy of the GitHub avatar), cropped to a circle; square images crop best.

Top bar links, footer links and the footer note are set in `zensical.toml` under `[project.extra]`. New pages also go into `nav` there.

## Layout and styling

- `overrides/main.html` replaces the theme's header, sidebars and footer on every page with the simple header and footer.
- `overrides/home.html` (landing page) and `overrides/list.html` (row pages) render the front matter; `overrides/partials/rows.html` is the row they share. `overrides/404.html` is the "not found" page.
- `docs/assets/stylesheets/site.css` holds all styling (colors are CSS variables at the top).
- Fonts (Inter, Source Serif 4, IBM Plex Mono) are self-hosted from `docs/assets/fonts/`; no requests go to Google Fonts.

## Deployment

`.github/workflows/pages.yml` builds and deploys the site on every push to `main`. In the repository settings, set *Pages → Source* to *GitHub Actions*.
