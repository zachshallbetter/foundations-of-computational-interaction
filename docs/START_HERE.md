# Start Here

This repository has one working structure and one archive.

1. `01_Knowledge_System_of_Record` — canonical concepts, definitions, specifications, registry, indexes, and graphs.
2. `02_Research_Papers` — scholarly arguments and provenance.
3. `03_External_Literature` — citations and links for supporting literature.
4. `04_Reference` — bibliography, citation maps, handbooks, templates, schemas, and figures.
5. `05_Publication` — style guidance, editorial reports, publication reports, and bibliography audits.
6. `90_Project` — decisions, audits, Version 2 planning, manifests, and historical releases.

## Authority

The Knowledge System of Record is authoritative for definitions and contracts. Research papers provide argument and provenance. The canonical registry is an index inside the Knowledge System of Record, not a second source of truth. The verified bibliography under `04_Reference/Bibliography/Verified_v1.1.2` supersedes earlier bibliography exports for publication use.

## Lossless refactor

No source release package was deleted. Every input package is kept under `90_Project/Previous_Releases`, byte-for-byte except for three from which third-party material was removed (`90_Project/Release_Notes_v1.0.md` §3). Active files were reorganized into a simpler working tree. Consult `90_Project/Manifests/FILE_MANIFEST.csv` and `MIGRATION_MAP.md` for traceability.
