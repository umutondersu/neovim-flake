# A basic Nix Flake for Neovim 0.13 with Support for my personal configuration [here](https://www.github.com/umutondersu/nvim)

## Usage

```sh
nix run github:umutondersu/neovim-flake
```

## Updates and Releases

Releases are tagged after the bundled Neovim version (e.g. `v0.13.0`), with
flake-only releases suffixed (`v0.13.0-1`, `v0.13.0-2`, ...).

- **Daily flake update** (`update-flake.yml`): bumps `flake.lock` and cuts a new
  release **only for patch-level Neovim updates** (e.g. `0.13.0` -> `0.13.1`).
  Minor/major bumps (e.g. `0.13` -> `0.14`) are intentionally skipped and must
  be done manually.
- **Flake releases** (`release-flake.yml`): pushing changes to `flake.nix` on
  `main` automatically creates the next suffixed release. Prefix the commit
  subject with `wip`/`fixup`/`squash` or include `[skip release]` to skip it.
  You can also run the workflow manually from the Actions tab.
