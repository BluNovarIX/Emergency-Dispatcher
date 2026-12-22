# UK Operational Facilities Dataset

This directory defines the canonical data contract for the UK-wide Emergency Dispatcher location database.

## Scope

The dataset is intended to cover England, Scotland, Wales and Northern Ireland:
- Police operational stations and operational response bases
- Active prisons and young offender institutions
- Ambulance stations and frontline response bases
- Fire and rescue stations, including on-call/retained stations
- NHS hospital sites (exclude private hospitals)
- Commercial vehicle recovery/towing depots
- Specialist facilities (HART, HEMS/air ambulance, police firearms/dog/roads/marine units, fire USAR/HazMat/water rescue)

## Operational inclusion policy

A location is eligible because it supports operational service delivery, not because it is open to the public. Secure prisons and restricted police/ambulance/fire bases are valid records.

Exclude closed or disused sites, museums/heritage buildings, forensic-only facilities, training-only facilities without frontline deployment, ordinary administrative offices without operational units, private hospitals, and duplicate site records.

Specialist teams based inside an ordinary station should be represented as a capability attached to the parent station (`parent_facility_id`), not as a second physical point. A separately located specialist base gets its own record in the `specialist` category and identifies its `parent_service`.

## Record format

The canonical record contract is in `uk-operational-facilities.schema.json`.

Recommended game-facing format is GeoJSON `FeatureCollection`, with one Point feature per physical site. Store coordinates in WGS84 order `[longitude, latitude]`. Keep full normalized properties on each feature. Missing coordinates must not be fabricated.

## Status and verification

- `active`: current evidence confirms the site is operational.
- `unverified`: credible location record, but current operational status or exact site position is not yet confirmed.
- `closed`: retained only in source/audit staging; never expose to normal game location selection.

Do not publish `unverified` or `closed` records as active build locations. Keep source attribution and `last_verified` per record. Recheck source data before each production refresh.

## Source strategy and known limitations

Use authoritative service/operator sources wherever possible, and use third-party directories only as discovery aids pending confirmation:

- Police: force estate/station lists and local policing maps. Public contact-point directories can include former, public-facing or non-frontline premises and must be filtered. PSNI distinguishes public local-policing information from disclosure of active dispatch-capable locations.
- Fire: Home Office fire-station data for England; obtain separate service-level data for Scotland, Wales and Northern Ireland. Retained/on-call stations are operational and should be included.
- Ambulance: ambulance trust station/base lists and FOI/open-data releases. Include frontline response bases; exclude patient-transport-only depots unless they also host emergency frontline response.
- Prisons: HMPPS establishment pages for England and Wales, Scottish Prison Service for Scotland, and Northern Ireland Prison Service for Northern Ireland. Verify temporarily closed sites individually.
- Hospitals: NHS ODS/NHS service datasets; filter to NHS-operated hospital sites and remove private providers, standalone clinics and non-hospital service points.
- Recovery: business/operator directories are discovery sources only. Verify the business is trading and provides towing/recovery, then record the actual depot/operating base rather than a generic coverage area.
- Specialist: verify the team/base with its service or operator. Air ambulance charities and partner organisations may be included when they provide operational emergency response, with operator clearly identified.

Some public sources do not publish a complete operational station estate or exact GPS positions. Do not infer active status from a name, postcode or map listing alone. Where disclosure is restricted, retain only information lawfully published for mapping; do not attempt to identify confidential or non-public deployment locations.

## Current build state

This commit adds the canonical schema and inclusion rules. It does not claim that the complete national record set has been assembled or verified yet. Generate GeoJSON/JSON/CSV exports only after source collection, deduplication, operational-status checks and coordinate validation are complete.
