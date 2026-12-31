# LoBi brand preview

This branch prepares a static, branded link to the R07 public survey preview only. It contains no backend, customer data, credentials, dashboard or production survey.

- Root: a temporary entry page, not a final brand website.
- /survey/: fixed redirect to the existing R07 public preview; no incoming query parameters are forwarded.
- Before enabling Pages: verify the destination in a signed-out browser, confirm it remains preview-only with no persistent writes or admin routes, and check iOS Safari. Do not repoint to a production or private admin endpoint.
- R08/V05 is a separate development checkpoint; update the redirect only after that preview is tested and approved.
- No new paid service. No production release or official QR.
- GitHub Pages activation is not performed by this branch. Review GitHub Pages terms before expanding into a commercial site.
