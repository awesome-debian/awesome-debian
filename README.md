# Awesome Debian Image Building

A curated list of tools for building custom Debian OS images with GitHub
Actions, plus a directory of real-world [debos](https://github.com/go-debos/debos)
recipes any org or individual can copy and build.

Want to build your own custom Debian image right now? Start with
[**debos-custom-os**](https://github.com/awesome-debian/debos-custom-os) — fork
it, edit `recipe.yaml`, push. No infra to set up.

## Core tooling

- [go-debos/debos](https://github.com/go-debos/debos) — the OS image
  builder this whole list is built around. YAML recipes in, custom Debian
  (or Arch/Apertis) images out.
- [debos actions reference](https://pkg.go.dev/github.com/go-debos/debos/actions) —
  every action (`debootstrap`, `apt`, `overlay`, `image-partition`, `pack`, ...)
  and the recipe templating syntax.
- [fakemachine](https://github.com/go-debos/fakemachine) — the KVM/QEMU
  sandbox debos runs builds in, also usable standalone.

## Starter templates

- [debos-custom-os](https://github.com/awesome-debian/debos-custom-os) — GitHub
  Actions template: fork it, edit the recipe, get a built image as a
  workflow artifact.
- [debos-build-action](https://github.com/awesome-debian/debos-build-action) —
  the composite Action `debos-custom-os` (and your own repo, if you don't
  want to fork the template) calls to actually run the build. Pulls debos
  straight from upstream (`ghcr.io/go-debos/debos`), single source of truth
  for the build logic.

## Package sources (beyond Debian stable)

- [latest-debs](https://latest-debs.github.io) — apt repo of fast-moving
  dev tools (uv, neovim, lazygit, ripgrep, ...) repackaged within hours of
  upstream release, for when Debian stable's freeze is too frozen. Signed,
  multi-arch, drop-in `sources.list.d` entry.

## Community recipes

Real `recipe.yaml` files from orgs/individuals building their own image.
Browse [`recipes/`](recipes/) or add yours — see [CONTRIBUTING.md](CONTRIBUTING.md).

| Recipe | What it builds | Maintainer |
|---|---|---|
| [_template](recipes/_template) | Starting point — copy this folder | — |

## Contributing

Links, tools, and recipes welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).
