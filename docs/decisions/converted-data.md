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
- **Surface and corrosion (LOD-AM/planning#128, owner 2026-12-27): a local type on the sample.** What was measured is a
  property of the sample, not of the object (its metal is what `P45` says) nor of each value. Metal gets no type, so
  released data don't change. Not chosen: leaving such analyses out, a remark only (queries don't see it), and a separate
  class of analysis (AFO's classes say how something was measured, not what). An AAT match is still open: Getty's search was down on 2026-12-27.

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
- A phase has at most one culture (owner, 2026-12-23): some phases of the database have years but no known culture,
  because they are broad ranges ("Early Bronze Age (Georgia), not dated closer") or groups of imports. Such a phase
  has no `P9i_forms_part_of`. A culture "unknown" would say that all of them belong together.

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

## Stable IRIs; literature without persons and journals (2026-12-12, LOD-AM/planning#70)

Decided by the owner in chat, before the first statement (planning#51): a nanopublication can't be
changed after publishing, so what it points to must keep its IRI. LOD-AM is early enough that IRIs
could still change once.
- **Persistence:** released IRIs keep resolving and keep their meaning (CONVENTIONS "IRIs"). An IRI
  never contains what can be corrected; uuids are stored, not derived. Unreleased records stay free.
- **Publications: `/id/pub/<uuid>` for all,** from a stored `id_uuid` of the database's `literature`
  row. Before, a publication with a DOI had the DOI URL as its IRI (so no LOD-AM IRI, no page under
  `/id/` and no content negotiation) and one without had `pub/<citation-key>`, which changed with the
  key, or when a DOI turned up. The DOI stays as `prism:doi`; statements about the paper itself can
  still use it.
- **No person resources for literature; authors and editors as one string each** (`dc:creator`,
  `dc:contributor`). Zotero has no identifier per author, so person IRIs were derived from the
  spelling of the name: a corrected spelling gave a new IRI, and initials or variants split one
  person into several. External identifiers (Wikidata, ORCID, GND) were considered; matching by
  hand isn't worth it while linking an author's publications isn't in LOD-AM's scope. One string
  (not one value per author) keeps the order, which RDF loses for repeated values; the website had
  to guess the first author from the citation key. `dcterms:creator` is not used: its range is an
  agent. Persons may come back when LOD-AM has more sources.
- **Journals as text** (`prism:publicationName`), for the same reason: their IRIs were derived from
  the title, and 13 of 16 journals in the Zotero group have no ISSN (2026-12-12).
