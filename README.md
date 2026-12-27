# Alexandra Ruiz: the example portfolio

This is the worked example for [Xanthan](https://xanthan-web.github.io)'s Portfolio starter. Alexandra Ruiz is not a real person. Her site shows what the starter looks like once someone has filled it in: a homepage with a featured project, a research page with a live map, a story map, a teaching page, photographs, and a CV.

See it at <https://xanthan-web.github.io/alexandra-ruiz/>.

## Make one of your own

Start from the [Portfolio starter](https://github.com/xanthan-web/portfolio-template), not from this repository. The starter has the same pages with instructions in place of Alexandra's text. The [starter chooser](https://xanthan-web.github.io/docs/getting-started/templates) walks through the first steps.

## What is whose

- The pages at the top level (`index.md`, `research.md`, `teaching.md`, `photographs.md`, `cv.md`), the story map in `projects/`, and the files in `_data/` are this site's own.
- `_includes/`, `_layouts/`, `assets/css/`, `assets/js/`, `docs/` and `scrollstories/` come from Xanthan and are replaced whenever this site is brought up to date. `_config.yml` keeps `docs/` and `scrollstories/` out of the published site, so that a search here finds Alexandra's pages only.

## Preview it locally

```bash
bundle install
bundle exec jekyll serve
```

Then open <http://127.0.0.1:4000/alexandra-ruiz/>.
