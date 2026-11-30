# BreachSpider

[BreachSpider](https://breachspider.com) matches industrial (ICS/OT) and IT devices to the CVEs that affect their
exact firmware version. You send vendor, product and version as your inventory writes them; it returns the CVEs for
that version, each with the affected range, its source (vendor CSAF advisory, CISA ICS advisory or NVD) and the
vendor's fix or mitigation. Results it cannot resolve are marked as needing review, never as clean.

## OpenAPI

The public OpenAPI description is at https://breachspider.com/openapi.json. Import it in Shuffle's app creator
(Apps > Create app > import from URL).

## Authentication

Bearer token in the `Authorization` header: `Authorization: Bearer bs_live_...`. Get a key from the
[developer page](https://breachspider.com/developers).

## Main actions

| Action | Method and path | Use |
|---|---|---|
| Correlate devices | `POST /api/v1/assets/correlate-cves` | CVEs for each device's exact version, with source and fix (up to 25 devices per call on a trial key) |
| Check for changes | `POST /api/v1/assets/correlate-cves/check` | Re-check devices by the `result_hash` of an earlier result; says whether each result changed |
| Look up a CVE | `GET /api/v1/cves/{cve_id}` | One CVE with its affected ranges |
| Known exploited | `GET /api/v1/cves/kev` | CVEs in the CISA Known Exploited Vulnerabilities catalog |
| Catalog search | `GET /api/v1/catalog/products` | Find a product as the catalog names it |

Example request body for **Correlate devices**:

```json
{"assets": [{"asset_id": "EXAMPLE-SWITCH-01", "vendor": "Moxa", "product": "EDS-518A", "version": "V3.5"}]}
```

Use a neutral `asset_id`; do not send host names, IP or MAC addresses or serial numbers.

## Workflow ideas

- Asset inventory or CMDB export -> Correlate devices -> open a ticket for findings with `match_tier` RANGE or EXACT
  and a known-exploited flag.
- Scheduled Check for changes on stored `result_hash` values -> notify only when findings change.

Docs: https://breachspider.com/docs/api/overview/ · Support: https://breachspider.com/support
