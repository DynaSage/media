# DynaSage — media

Companion repo for **[blog.dynasage.com](https://blog.dynasage.com)**. It exists only to host
large, regenerable assets **off** the blog so the blog's published site stays under GitHub Pages'
~1 GB limit. Nothing here is written by hand.

## What's here

- **`search` branch** — the [Pagefind](https://pagefind.app) search index for the whole blog
  (~70 MB and growing with every post). It is served by this repo's GitHub Pages site at
  **https://dynasage.github.io/media/pagefind/** and loaded cross-origin by the blog's
  `static/js/search.js`.
- **`main` branch** — just this README. It's the repo's default branch so the landing page
  explains itself; it is **not** served by Pages.

## How the index gets here (don't edit it by hand)

The blog's deploy workflow (`.github/workflows/pages.yml` in the blog repo) does this on every
build:

1. Builds the site and runs Pagefind to generate the index.
2. **Force-pushes** the index into the `search` branch here, nested under `pagefind/`.
3. Deletes the index from the blog's own published site, so those ~70 MB don't count against
   the blog's 1 GB budget.

The `search` branch is **force-pushed every build** (orphan history, so it never grows). Any
manual commit to `search` will be overwritten on the next deploy — don't bother editing it.

If the push ever fails, the workflow keeps the index on the blog itself for that run, so search
never breaks.

## Settings that must stay as they are

- **Pages → Source:** Deploy from a branch → **`search`** / **`/ (root)`**. If this changes,
  blog search breaks (it falls back to the blog's own `/pagefind/`, which the deploy removes).
- **Deploy key:** a write-access deploy key named `media-deploy-key` lets the blog's Actions
  push the `search` branch. Its private half is the `MEDIA_DEPLOY_KEY` secret on the **blog**
  repo. Rotate both halves together if it's ever compromised.
- **Repo must stay public** so GitHub Pages serves it for free.

## Future use

Uploaded blog images may later be offloaded here too. They can't live on `search` (it's wiped
every build), so they'd go on their own branch — `main` is the natural home for that.
