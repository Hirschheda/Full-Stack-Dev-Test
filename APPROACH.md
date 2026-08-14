# Approach

## What I built

A single-page **Field Estimate** tool (`index.html`) that loads the existing JSON data and lets a tech:

1. Select a customer (with property context)
2. Add labor by job type/level with editable hours
3. Add equipment/parts from the catalog
4. See a live total
5. Print / share a clean estimate

No framework, no build step, no backend. Run with any static file server.

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Why these choices

- **Least code for the real job:** techs need lookup + math + a readable quote. One HTML file covers that without setup friction.
- **Normalize messy data in place:** the exports disagree on keys (`baseCost`/`base_cost`, `squareFootage`/`sqft`, `propertyType`/`property_type`). A few `??` fallbacks handle that without a data pipeline.
- **Print as the share path:** every phone can print-to-PDF or AirDrop without auth, email, or storage.

## With more time

- Offline / PWA so it works with bad job-site signal
- Job templates (e.g. “capacitor swap”) with prefilled line items
- Persist estimates for the office
- Search/filter on large equipment catalogs
- Auth + role-aware pricing if rolled out company-wide
