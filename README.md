# Opentheory Hyperspace

Source for [Hyperspace](https://hyperspace.opentheory.net/), a standalone alternate take on [opentheory.net](https://opentheory.net/). It is not the source for the main site.

Open [`index.html`](index.html) to view the static site locally. [`_headers`](_headers) defines the hosting response headers. There are no packages to install or build; run the same checks as CI with `python3 -B -m unittest discover -s tests -v`.

The site is hosted on Cloudflare Pages. GitHub Actions runs checks, not a deployment. The site files are `index.html` and `_headers`; documentation and tests are not site output.
