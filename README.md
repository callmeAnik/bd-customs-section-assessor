# BD Customs Section Assessor

Upload a Proforma Invoice (Excel) and see which customs **section** it falls under, based on the highest total amount per section. Works fully in the browser. Your file is never uploaded anywhere.

**Live app:** https://callmeAnik.github.io/bd-customs-section-assessor/

## How to use
1. Choose a **port** (each port has its own section table).
2. Drop your PI Excel file.
3. Check the sheet and columns, then read the result. Export PDF, CSV or JSON.

## Add a new port
1. Copy `ports/port-1.json` to `ports/my-port.json` and edit the sections.
2. Add one line to `ports/index.json`:
   `{ "id": "my-port", "name": "My Port Name", "file": "my-port.json" }`
3. Commit. The new port appears in the dropdown within a minute.

## Section file format
```json
{ "name": "My Port Name",
  "sections": [ { "name": "Section 1", "range": "01-14", "from": 100, "to": 1499 } ] }
```
`from` and `to` are the lowest and highest first-4-digit HS values the section covers.

## Run locally
Opening `index.html` directly uses the built-in table only. To test ports locally, run
`python -m http.server` in this folder and open http://localhost:8000
