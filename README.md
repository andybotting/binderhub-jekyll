# Jekyll on BinderHub

A [repo2docker](https://repo2docker.readthedocs.io/) environment for BinderHub
with Ruby, Jekyll and VS Code (code-server) for writing and previewing Jekyll
sites in the browser.

It is the BinderHub equivalent of the Nectar Tutorials Murano app
(`murano/apps/NectarTutorials`). That app builds a VM with Ruby and Bundler
and serves Jekyll on port 4000. This repo gives the same environment as a
container, with the Jekyll preview served through the Jupyter proxy instead
of an open port.

## What you get

| Tool | Source | Where |
| --- | --- | --- |
| Ruby 3.3, Bundler, Jekyll | conda-forge `ruby`, RubyGems | terminal |
| VS Code | conda-forge `code-server`, `jupyter-vscode-proxy` | `<server>/vscode/` |
| Live Jekyll preview | `jupyter-server-proxy` | `<server>/jekyll/` |
| JupyterLab | repo2docker default | `<server>/lab` |

Both VS Code and the Jekyll site also appear as tiles in the JupyterLab
launcher.

## Launching

Add `urlpath` to a BinderHub launch link to open a specific tool, for example:

- VS Code: `https://<binderhub>/v2/<provider>/<repo>/<ref>?urlpath=vscode/`
- Jekyll preview: `https://<binderhub>/v2/<provider>/<repo>/<ref>?urlpath=jekyll/`

The first request to `/jekyll/` starts `jekyll serve`, which can take some
time on first build.

## Using your own site

The repo root holds a minimal starter site (`Gemfile`, `_config.yml`,
`index.md`). To use your own site, either:

- copy the `binder/` directory into your Jekyll site's repo, or
- replace the starter site files in a fork of this repo.

At build time `postBuild` runs `bundle install` if there is a `Gemfile` in the
repo root. To serve a site from a different directory, set
`JEKYLL_SITE_DIR` in the environment.

## How it works

- `binder/environment.yml`: Python, Ruby, compilers (for native gem
  extensions), code-server and the Jupyter proxy packages, all from
  conda-forge.
- `binder/postBuild`: installs Bundler and Jekyll into the conda environment,
  runs `bundle install`, registers the Jekyll proxy and installs VS Code
  extensions.
- `binder/jekyll-serve`: wrapper that runs `jekyll serve` with `--baseurl`
  set to the proxy path so links resolve.
- `binder/jupyter_server_config.json`: `jupyter-server-proxy` configuration
  for the `/jekyll/` endpoint, installed as the notebook environment's
  top-level Jupyter Server config.

Gems are installed into the conda environment rather than `$HOME`, so they
remain available when a hub mounts persistent storage over the home directory.

## Known limitations

- LiveReload is not available through the proxy. Refresh the page after
  saving; Jekyll rebuilds the site automatically.
- Absolute links in a site must use `{{ site.baseurl }}` or the
  `relative_url` filter to work behind the proxy.

## Building locally

```bash
pip install jupyter-repo2docker
repo2docker .
```
