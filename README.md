# Certification image service

A small test service on the test base image. It is made for a product test; nothing depends on it.

- `images.yml` makes four images: `stable`, `good` and `bad` (half its answers are errors) are signed; `unsigned` is not, on purpose.
- `commit-scan.yml` runs for every commit on main: it builds that commit's image, scans it and keeps the scanner's report.
- `cert-service-release.yml` builds, signs and publishes the image of one release. When Helio started the run, it points the tag `released` at that image.
- A test server fetches the tag `released`, checks the signature and the build record, and runs that image. GitHub has no access to the server.
