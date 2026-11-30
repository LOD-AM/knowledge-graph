# Decisions for converted data (2026-11-16)

Decided by the owner in #19, #20 and #21 (option 1 each), before the R2RML converter
in LOD-AM/ingest. The patterns are in [CONVENTIONS.md](../../CONVENTIONS.md).

- **#20 IRIs from `id_uuid`: typed path** `/id/<kind>/<uuid>`. The class can be read from the
  IRI, and the website and web server can route entity pages by kind. Drawback accepted: if
  a record ever changes kind (feature ↔ site), its IRI changes. Integer ids in the source are
  only unique per site, and names change, so neither can be used. Helper nodes use
  `<record IRI>/<role>` (slash, not hash): each stays addressable on its own.
- **#19 finds without a feature: `crm:P53_has_former_or_current_location` → the site's place.**
  One triple, a shortcut in the spirit of `P8i_witnessed`. It reuses the place and geometry of
  the site. Not chosen: a CRMsci `S19_Encounter_Event` per find (no data for the event) and an
  "unspecified context" feature per site (a feature we know nothing about).
- **#21 "not detected": value-less measurement typed `:not_detected`.** AFO 2025/12 has no term
  for "not detected" or a limit of detection. Writing `0` would compute a value; leaving the
  measurement out would make "not detected" indistinguishable from "not analysed". The node is
  also a `crm:E54_Dimension` so that `crm:P2_has_type` stays within its CRM domain; measured
  values don't get a CRM class yet (that belongs to #17, the CRM ↔ AFO mapping).

## Site names and location certainty (2026-11-16, LOD-AM/ingest#31)

The owner accepted both proposals.
- **Name as reported:** a typed `E41_Appellation`, not a note: it is a name, and the website
  and queries can show "as published: …" next to the normalised label.
- **Location certainty:** a local type on the *place* (not the site), because it says something
  about the point, not about the site. Three values, as in the database's
  `site_location_certainty` column.

## Phases and cultures (2026-11-16, LOD-AM/ingest#17)

The owner: "A culture should consist out of its phases (zt). It's equivalent to find_character_id
and type_id … take into consideration, that we want to get them into PeriodO later."
- The culture `P9_consists_of` its phases, like a class and its types; contexts point to the
  phase only, so the culture is not stated twice and cannot contradict the phase.
- Each phase is `skos:inScheme` its chronology system (the database's `zt_type`, each with its
  publication): PeriodO groups period definitions in one collection per source, so each
  chronology system can become one PeriodO collection, and the phase IRIs can later point to
  (or be replaced by) PeriodO ARKs.

## Base IRI on w3id.org (2026-11-27, LOD-AM/planning#53)

Decided by the owner, all five points as proposed. Registered as perma-id/w3id.org#7325
(files in [docs/w3id/lod-am/](../w3id/lod-am/)); the redirect works since 2026-11-30.
- **Full switch:** every IRI LOD-AM mints is `https://w3id.org/lod-am/id/…`. The IRIs should
  outlive the domain and the server: if `lod-am.net` lapses or the hosting moves, only the
  redirect at w3id changes, not the data. An alias that merely forwards to `lod-am.net` IRIs
  was not chosen, because the data would still name `lod-am.net`.
- **Path `w3id.org/lod-am/`, `/id/` kept:** w3id forwards every path 1:1 (302) to
  `https://lod-am.net/<path>`, where the web server answers by content negotiation as
  before. Later paths (data dumps, vocabularies) follow the same rule.
- **No `owl:sameAs` to the old `lod-am.net/id/…` IRIs:** only one publication was public, and
  the old IRIs keep resolving, because they are where the pages are served. `make check`
  rejects them as identifiers.
- **Graph names in the triplestore stay** on `lod-am.net`: they are internal.
- Not moved: the shapes namespace `https://lod-am.net/shapes/` (names of SHACL shapes, not data).
