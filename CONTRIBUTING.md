# Contributing

## Add a link

PR against the relevant section of `README.md`. One line: name, link, one
sentence on what it does.

## Add your recipe

1. Copy `recipes/_template/` to `recipes/<your-org-or-project>/`.
2. Put your `recipe.yaml` there, plus any `scripts/`/`overlays/` it needs
   (same layout as [debos-custom-os](https://github.com/awesome-debian/debos-custom-os)).
3. Add a one-paragraph `README.md` in your folder: what the image is for,
   which architectures/suites you build, anything a fork needs to change
   (secrets, package lists).
4. Confirm it actually builds — fork `debos-custom-os`, drop your files in,
   run the workflow — before opening the PR. This repo doesn't run your
   recipe in CI; the maintainers spot-check on review.
5. Add a row to the Community recipes table in `README.md`.

Keep secrets out of recipes — SSH keys, tokens, etc. belong in the
*consuming* repo's Action secrets, never committed here.
