# NetForge Connector: Cisco Meraki — CLAUDE.md

## What this is
Vendor connector plugin for NetForge. Pure JSON — no code, no build step.
Loaded at runtime by `netforge-core` via jsDelivr CDN.

## Files
- `netforge-plugin.json` — plugin manifest (version, families, entry point)
- `connector.json` — all product data, design rules, compatibility rules, accessories

## Schema
Defined in `netforge-core/src/types/connector.ts`. Any change to connector.json
must conform to that schema or the plugin loader will reject it.

## Coverage
- **MX**: MX67, MX68, MX75, MX85, MX95, MX105, MX250, MX450
- **MS**: MS120 (8/8FP/24/24P/48/48FP), MS130 (8/24/24P/48), MS250 (24/48), MS350 (24/48FP), MS390 (24/48)
- **MR/CW**: MR28, MR36, MR44, MR46, MR56, MR57, CW9164I, CW9166I

## Not yet covered
- MG (cellular gateways)
- Z-series (teleworker)
- vMX (virtual)
- MV (cameras)
- Transceiver optics

## SKU patterns
License SKUs use `{{MODEL}}`, `{{TIER}}`, `{{TERM}}` interpolation tokens.
NetForge core resolves these — do not hardcode resolved SKUs here.

Example: `"LIC-{{MODEL}}-ENT-{{TERM}}"` + MX75 + 3Y → `LIC-MX75-ENT-3Y`

## Design rules
Rules are declarative — `field`, `comparison`, and `message` template.
The constraint engine in `netforge-core/src/engine/bom.ts` executes them.
Do not add JavaScript or logic here.

## Updating specs
Check Meraki datasheets at https://meraki.cisco.com/product-collateral/
Partner price lists come from Cisco Commerce Workspace (CCW) — parse with
`netforge-core/src/engine/priceList.ts`.
