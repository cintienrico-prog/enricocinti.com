# enricocinti.com

Static site built with [Zola](https://www.getzola.org) and a Nix flake. It
lives in `website/` of the `nixos` repo; the VPS splits that folder out to the
public `cintienrico-prog/enricocinti.com` repo, whose GitHub Action
(`.github/workflows/deploy.yml`: `nix flake check`, then `nix build .#site`)
deploys www.enricocinti.com to GitHub Pages.

## Day to day

| I want to…                         | Edit                                          |
|------------------------------------|-----------------------------------------------|
| add or fix a publication           | `data/publications.bib` in MyCV (below)       |
| add a course or a supervised thesis | `data/teaching.csv` / `supervision.csv` in MyCV |
| update the CV                      | MyCV (`main.tex`), on Overleaf or in its repo |
| change the about / home text       | `content/about.md`, `content/_index.md`       |
| put a paper on the site            | `papers/` (see `papers/README.md`)            |
| change links, the nav, the photo   | `config.toml` (`[extra]`)                     |
| change the colours                 | `palette` / `scheme` in `config.toml`; palettes in `data/palettes.toml` |
| change layout or fonts             | `templates/`, `static/style.css` (no colours there) |

Preview with live reload:

```sh
nix run          # serves http://127.0.0.1:1111
```

Publish: `nixos-save "…"`. The push reaches the VPS, which pushes the split
repo to GitHub, and the Action deploys. A failing check leaves the live site
as it was. The VPS also serves a tailnet preview (`:8444`), updated by
`deploy-vps`.

The flake only sees files git knows about: track new files before `nix
build`.

## CV, publications and teaching: MyCV

The CV and the lists on the site share one source, the MyCV repo (synced
with the Overleaf project of the same name, see `hosts/vps/README.md`).
`flake.nix` takes it as the input `cv-src`: it builds `cv.pdf` from
`main.tex`, and copies `publications.bib`, `teaching.csv` and
`supervision.csv` from its `data/` into `data/` here (gitignored) before
Zola runs.

After a change there:

```sh
nix flake update cv-src     # in website/
nixos-save "website: CV update"
```

Extra LaTeX packages for the CV go in `texliveMedium.withPackages` in
`flake.nix`. In `publications.bib`, authors are "First Last and First
Last"; the BibTeX loader fails on an `@` anywhere outside an entry,
comments included.

## Layout

```
config.toml               site settings, links, nav, palette
content/*.md              page text; content/papers/ the paper pages
data/palettes.toml        colour palettes (dark + light each)
papers/                   papers rendered from LaTeX (make4ht); local drafts in papers/local/ (gitignored)
templates/                HTML templates (Tera 2)
themes/                   the same palette for the docs site and the git pages (stagit, ndg)
static/                   copied as is: style.css, js/, fonts/, img/
flake.nix                 packages.site, packages.preview, mkSite, checks, `nix run`
```

`nix flake check`: the full build, internal links, and that every palette
is complete and `palette` / `scheme` are valid.

## Keyboard shortcuts

`h a p t` jump between pages, `j k` move through lists, Enter opens an
abstract. Set by `nav` in `config.toml`, implemented in `static/js/keys.js`.
The site works without JavaScript.
