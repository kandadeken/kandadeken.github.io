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
3. builds the site and runs every website test,
4. replaces this repository's site files with the build (this README and
   `.github/` stay), adds `release.json` naming the release and fingerprint,
   and pushes.

The database marks the release live only once
`https://kandadeken.github.io/release.json` shows that fingerprint. A failed
build changes nothing here, so the preview keeps the previous prices.
