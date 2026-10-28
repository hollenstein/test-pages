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
| `docs/projects.md`      | Projects                               |
| `docs/publications.md`  | Publications                           |
| `docs/talks.md`         | Talks & posters (put PDFs in `docs/assets/`) |
| `docs/notes/index.md`   | Notes (add one `.md` file per note)    |
| `docs/community.md`     | Hackathons, workshops, teaching        |

Open TODOs are marked with `TODO` (`grep -rn TODO docs zensical.toml`).

The landing page uses plain Markdown inside `<div class="…" markdown>` wrappers that only select the styling:

- **Projects / publications**: definition lists, one entry each:

  ```markdown
  [msreport](https://github.com/hollenstein/msreport)
  :   Processing and analysis of quantitative proteomics results
  ```

- **Tiles**: a list; the link fills the whole tile, the second line is the description.
- **Photo**: `docs/assets/images/profile-picture.jpg` (currently a copy of the GitHub avatar). Any image with the `{ .intro__photo }` class is cropped to a circle; square images crop best.

Top bar links, footer links and the footer note are set in `zensical.toml` under `[project.extra]`. New pages also go into `nav` there.

## Layout and styling

- `overrides/main.html` replaces the theme's header, sidebars and footer with the simple top bar and footer.
- `docs/assets/stylesheets/site.css` holds all styling (colors are CSS variables at the top).
- Fonts (Inter, Source Serif 4) are self-hosted from `docs/assets/fonts/`; no requests go to Google Fonts.

## Deployment

`.github/workflows/pages.yml` builds and deploys the site on every push to `main`. In the repository settings, set *Pages → Source* to *GitHub Actions*.
