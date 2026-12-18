# Night-sky

Notes for Claude sessions working in this repo.

## PWA identity rules (shared origin)

This app shares the origin `https://robertwalterj.github.io/` with the author's other apps, so browser storage and Chrome install records are shared. If you fork it to your own GitHub Pages, the same rules apply to your origin.

- Manifest `id` is unique and never the origin root: use `/<repo>/`. `scope` and `start_url` stay in this app's own folder, with no `#fragment`.
- Every cache, localStorage key and IndexedDB name carries this app's prefix.
- The service worker `activate` step deletes only caches with this app's prefix (beware overlapping prefixes). Never call global `caches.match()`; use `caches.open(OWN).then(c => c.match(req))`.
- Never serve `manifest.webmanifest` cache-first. Bump the cache name when the shell changes.
- Never edit a generated `docs/` by hand: fix the source and rebuild.
- Changing the id or scope makes Chrome treat this as a new app: tell users to uninstall and reinstall.
- If Chrome says "already installed" when it is not, add an in-page Install button (`beforeinstallprompt`) before anything drastic. Never suggest clearing site data for the whole origin without warning, because it resets every app's saved progress.

## GitHub Actions minutes

Use as few Actions minutes as the work requires. Minutes are shared across
a whole GitHub account; private repositories pay for them (Windows runners
at a higher rate), public ones get standard runners free. Once the
allowance runs out, GitHub stops starting jobs in every repository.

- Batch changes into one push. Never push again just to re-run CI; test
  locally first.
- Workflows run only when needed: main or manual dispatch, not every
  branch; skip documentation-only changes (`paths-ignore`); run expensive
  jobs (Windows builds) only when they will publish.
- No trial-and-error on CI in a private repository. If a workflow change
  must be tried, run it once, deliberately, and say what it costs.
- Scheduled jobs: the longest interval that still does the job.
