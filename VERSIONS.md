# StockPilot Versions and Release Policy

**Current documentation baseline:** 0.2.0  
**Current software release:** Not yet started

## Versioning

Use Semantic Versioning for software releases: `MAJOR.MINOR.PATCH`.
- MAJOR: incompatible API or product behaviour changes.
- MINOR: backward-compatible functionality.
- PATCH: backward-compatible fixes.

Use document-pack versioning independently:
- `0.x`: discovery and evolving specifications; not production-approved.
- `1.0`: product foundation, PRD, architecture and core contracts reviewed and approved for implementation.
- Subsequent minor versions: compatible requirement/design additions.
- Major versions: material scope or architecture changes.

## Release records

Every release records:
- version and date;
- scope and requirement IDs;
- database migrations;
- API changes;
- model/ruleset versions where applicable;
- test and security evidence;
- known issues;
- deployment and rollback notes.

## Compatibility policy

- API changes must be documented in `docs/04-data-and-api/API_CONTRACTS.md`.
- Database migrations must be reviewed for forward/backward deployment safety.
- Forecast and reorder algorithm versions must be stored with generated results.
- Never overwrite historical recommendation inputs or model provenance.
- Update `CHANGELOG.md`, `STATUS.md` and traceability for each meaningful release.

## Current release state

`0.2.0` is a documentation baseline reflecting confirmed product foundation choices. It is not a claim that the application is implemented or production-ready.
