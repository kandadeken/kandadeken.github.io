# Preview: The Cement People (noindex test site)

A private preview copy of thecementpeople.com, not indexed by search engines.
None of this is on the live site; thecementpeople.com is unchanged.

## Price publishing test (from 7 December 2026)

The workflow `.github/workflows/publish-preview.yml` is started only by the
TCP test database (tcp-test), with a fine-grained token that can reach this
repository alone. For one catalogue release it:

1. checks the release text against its sha256 fingerprint,
2. turns it into the website's product data (`web/scripts/release-to-data.mjs`
   from the website repository's main branch),
3. builds the site and tests it: the price checks (every price in the price
   list, estimate, WhatsApp message, PDF quotation and what search engines
   read) when the website code it builds from already passed the whole suite
   on GitHub, otherwise the whole website suite,
4. adds `release.json` naming the release and fingerprint, and deploys the
   build with GitHub Pages' own deployment, which fails the run if Pages
   fails;
5. after a successful deployment, commits the same files to main as the
   record (this README and `.github/` stay).

The database marks the release live only once
`https://kandadeken.github.io/release.json` shows that fingerprint. A failed
build or deployment changes nothing on the site, so the preview keeps the
previous prices.

**Pages setting:** Settings → Pages → Source must be "GitHub Actions".
During the price-publishing test this workflow is the only way the site is
deployed: pushing files to main by hand does not change the site, so the
Back Office's pause on publishing can't be bypassed.
