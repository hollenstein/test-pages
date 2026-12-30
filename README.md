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

The landing page, Work, Publications, Talks and Community are lists of rows, edited as YAML in the page's front matter, one row per line:

```yaml
- { year: "2024", tag: Software, title: msreport, text: "One line of description", url: "https://github.com/hollenstein/msreport" }
- { year: "2024", title: "Paper title", journal: "Journal", part: "One line on my part", url: "https://doi.org/…" }
```

A row shows either `journal` and `part` (publications), `venue` and an optional `text` (talks), or an optional `tag` and `text`. Optional `authorship` (only for papers I led, e.g. `First author`) and `award` share one line above the description. A title with a real `url` is an underlined link; without one (empty or `"TODO"`) it is plain text. Quote values that contain a colon, comma or brace.

- **Landing page**: `tagline`, `role`, `affiliation`, `degree`, `intro`, `profiles` (the buttons), `work` and `publications` in `docs/index.md`.
- **Work, Publications, Talks, Community, Notes**: `title` in the front matter is the page title; the Markdown below the front matter is the intro next to it. `groups` holds the rows; each group has `items` and an optional `label`, and a group without a label sits right under the intro.
- **Photo**: `docs/assets/images/profile-picture.jpg` (currently a copy of the GitHub avatar), cropped to a circle; square images crop best.

Top bar links, footer links and the footer note are set in `zensical.toml` under `[project.extra]`. New pages also go into `nav` under `[project]`.

## Layout and styling

- `overrides/main.html` replaces the theme's header, sidebars and footer on every page with the simple header and footer. The header includes the theme's palette toggle, which the theme's JavaScript runs.
- `overrides/home.html` (landing page) and `overrides/list.html` (subpages) render the front matter on the same two-column grid; `overrides/partials/rows.html` is the row they share. `overrides/404.html` is the "not found" page.
- `overrides/partials/spectrum.svg` is the decorative, animated spectrum on the landing page. To remove it, delete its `include` line in `home.html` and the `.dh-spectrum` rules in the stylesheet.
- `docs/assets/stylesheets/theme.css` holds all styling. Colors are CSS variables at the top, one set per theme.
- There are two themes, warm grey (`default`) and black (`slate`), set under `[[project.theme.palette]]` in `zensical.toml`. The first visit follows the system setting, and the toggle in the header overrides it. To fix one theme and hide the toggle, keep only its palette entry and drop its `media` line.
- Fonts (Cormorant, Manrope, IBM Plex Mono) are self-hosted from `docs/assets/fonts/`; no requests go to Google Fonts.

## Deployment

`.github/workflows/pages.yml` builds and deploys the site on every push to `main`. In the repository settings, set *Pages → Source* to *GitHub Actions*.
