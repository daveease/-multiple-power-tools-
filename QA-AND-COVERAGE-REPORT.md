# V5 Coverage and QA Report (Multiple Power Tools Co. Nig. Ltd.)

## Catalogue image audit (225 records, unique IDs verified)
| Image class | Records |
|---|---|
| Manufacturer-hosted, model-specific | 4 |
| Distributor / retailer / marketplace reference | 13 |
| Illustrative stock photo (NOT the listed product) | 208 |
Only 4 records carry a verified model number. Per-record detail: IMAGE-COVERAGE-REPORT.csv.

## Changed in V5
- Added "Photo type" filter to the gallery (all / manufacturer-hosted / retail reference / illustrative).

## Not done
- Bulk import of manufacturer catalogue images: not possible here (no internet from the build sandbox; bulk copying brand catalogues also breaches their image terms). Needs per-model sourcing or written permission.
- Most records are generic types (e.g. "Circular Saw") with no model, so no authentic photo can be matched.

## Tests
- Passed: catalogue JSON parses, 225 unique IDs; filter predicate counts 225/4/13/208.
- Run but inconclusive: Playwright (desktop+mobile) loaded the page with no JS errors, but the product grid rendered 0 cards. Likely cause: Three.js loads from a CDN that is unreachable in the sandbox, which stops the app script; not confirmed. Needs a retest with internet.
- Not performed: physical devices, ZIP/gallery interaction tests, WebGL, image fallback tests.
