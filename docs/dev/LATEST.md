# Current development direction

**CI mode: `STANDARD_CI` (required PR gate active).**

This public repository maintains one small compatibility gateway: legacy `mykcs.github.io` links lead directly to the current canonical personal homepage. Keep its source public-safe and its redirect behavior easy to inspect.

GitHub owns source, pull requests and the small redirect-integrity gate. The strict `main` ruleset requires GitHub Actions check `Repository validation` (integration ID `15368`). Its workflow checks out the exact PR head and runs only `python3 scripts/validate_redirects.py`; it does not build the Astro site or publish the canonical homepage. GitHub Pages publishes the root static files from `main`. Vercel serves the full canonical homepage from the separate private source repository. CircleCI and Cloudflare Workers have no gateway build, runtime or scheduling role here.

The root redirect files and live GitHub Pages settings own current behavior. The [Wish](../wish/LATEST.md) owns the reason this stable entry exists; this folder explains its development and CI choices.

## Recurring engineering and performance review

Every **30 calendar days**, review redirect correctness, target health, accessibility and unnecessary payload; every **90 days**, reassess the gateway's scope and maintenance cost. Investigate confirmed regressions promptly. Preserve canonical targets, compatibility routes, access and existing validation. Record the evidence and next review date; a justified no-change result completes the review. Do not add services, builds or deployments merely to satisfy the cadence.
