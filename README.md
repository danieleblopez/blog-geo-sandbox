# blog-geo-sandbox

Sandbox for the Agentic "Blog GEO" publishing tools (CAS-192). It mimics an Astro site:
content in `src/content/blog/`, images in `src/assets/blog/`, pages in `src/pages/`.

The `content-check` workflow fails when a file changed by the PR contains the marker
`CI_FAIL`, so a test can turn CI red or green on demand. `main` requires that check.
