# Recipe template

Copy this folder to `recipes/<your-org-or-project>/`, then:

1. Rename this file's contents to describe your image (what it's for,
   supported architectures/suites, anything a fork needs to change).
2. Edit `recipe.yaml` — package list, hostname, extra `run`/`overlay`
   actions.
3. Add the `scripts/` and `overlays/` this recipe references (see
   [debos-custom-os](https://github.com/awesome-debian/debos-custom-os) for the
   full working set — `setup-user.sh`, `customize.sh`, `overlays/sudo/`,
   `overlays/ssh-key/`).
4. Build it by forking `debos-custom-os` and dropping these files in place
   of its defaults, or by copying `.github/workflows/build.yml` from there
   into your own repo.
