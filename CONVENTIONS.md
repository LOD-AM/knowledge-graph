# LOD-AM Modelling Conventions

The single source of truth for how LOD-AM data is modelled. The rules here
are enforced by `make check` (terms, domains/ranges, prefixes) and by
`shapes/lod-am.shacl.ttl` (`make validate`). If you change a rule, change the
shapes in the same PR. *Why* we chose each ontology/vocabulary is in
[docs/decisions/](docs/decisions/).

## Versions

| What | Version | Notes |
|---|---|---|
| CIDOC CRM | **7.1.3** (LTS) | `E22_Human-Made_Object`, not `Man-Made`; no `P71` |
| CRMsci | **3.2** (the release for CRM 7.1.3) | sampling only: `S2_Sample_Taking`, `S13_Sample`, `O3`, `O5` |
| CRMarchaeo | **2.1.1** (released for CRM 7.1.2; every CRM term it uses exists in 7.1.3) | object in feature: `AP21i_is_contained_in`, `A2_Stratigraphic_Volume_Unit` |
| Allotrope (AFO) | REC/2025/12 | opaque IDs, QUDT 1.1 units |
| FaBiO | current SPAR release | with Dublin Core, PRISM, FOAF |
| PROV-O | W3C Recommendation 2013-04-30 | statistical analysis runs only |

## IRIs

- **Base IRI** for everything LOD-AM mints: `https://w3id.org/lod-am/id/` (prefix `:`).
  It is a persistent identifier (w3id.org, LOD-AM/planning#53): w3id forwards every path 1:1 to
  `https://lod-am.net/…`, where the pages, Turtle and JSON-LD are served. `https://lod-am.net/id/…`
  is only that location, never an identifier in the data (`make check` rejects it).
- **Persistence** (owner, 2026-12-12, LOD-AM/planning#70): every IRI under
  `https://w3id.org/lod-am/id/` that has been in a release keeps resolving and keeps its meaning,
  and is never reused. This covers the records and their helper nodes (e.g. a single value,
  `/id/analysis/<uuid>/sn`), publications, analysis runs and the hand-written vocabularies
  (topics, feature types: a concept is never renamed; one that goes is deprecated). It holds from
  the first release with `pub/<uuid>` IRIs on; the earlier releases (0.2.1, 0.2.2) are archived with
  their IRIs. Records that were never released are not covered. So:
  - an IRI never contains what can be corrected (a name, title, citation key or reported number):
    uuids are minted once and stored in the research database;
  - a released record that is deleted or merged keeps its IRI, which then points to what replaced it
    (the terms are chosen when the first case happens);
  - statements (nanopublications) and other outside links may rely on these IRIs.
- Local names: `snake_case`, ASCII only, derived from the source
  (e.g. `:spearhead_1`, `:sample_ARSL31A`). Parts: `<parent>_<part>`
  (`:spearhead_1_blade`). Helper nodes: `<parent>_<role>`
  (`:spearhead_1_id`, `:assign_spearhead_1_type`, `:p03wskdnzgc_TIME_SPAN`).
- **Converted data** (records from a database with an `id_uuid`, #20) uses a typed path
  instead of readable names: `https://w3id.org/lod-am/id/<kind>/<uuid>`, uuid in lower case with
  hyphens. Kinds: `site` (E27), `feature` (E25), `find` (E22), `analysis` (E7, chemical and
  lead isotope), `period` (phases), `culture`, `chronology` (the system a phase belongs to),
  `type` (types, type groups and classes of the typology), `region`, `lab`, `pub` (publications,
  see Literature), `run` (a statistical analysis run, see Statistical analyses). There are no
  `person` or `journal` IRIs (planning#70: literature names them as text). Helper nodes without a uuid of their own hang below their record with a
  slash: `<record IRI>/<role>`, role in `snake_case` (`/id/find/<uuid>/id`,
  `/id/site/<uuid>/location`, `/id/analysis/<uuid>/sample`, `/id/analysis/<uuid>/sn`,
  `/id/analysis/<uuid>/pb207_pb206`). `make validate` checks the pattern and that `site`,
  `feature`, `find` and `analysis` IRIs carry their class. The hand-written `examples/` keep
  readable names, except publications: their IRIs are checked, so the example uses illustrative uuids.
- **Reuse external IRIs** wherever they exist: MaRDI items for statistical methods and software
  (only ids in [tools/mardi.tsv](tools/mardi.tsv)), Getty AAT concept IRIs
  (`http://vocab.getty.edu/aat/<id>`, never `/page/aat/`), PeriodO ARKs,
  Pleiades places (as identifiers, see Sites), ChEBI elements (only ids listed in
  [tools/chebi.tsv](tools/chebi.tsv), verified against ChEBI), Wikidata for nuclides and
  places (only ids in [tools/wikidata.tsv](tools/wikidata.tsv)), ROR for institutions.
  DOIs of publications are values (`prism:doi`), not their IRIs (see Literature).
- Prefixes: only those in [tools/prefixes.ttl](tools/prefixes.ttl), bound to
  exactly those namespaces.
- Never commit placeholder IRIs (`example.org`, `http://base/`).

## Labels

Main resources carry a language-tagged `rdfs:label`: objects, features, sites,
samples, analyses and groups. English (`@en`) should always be there (warning
if missing); add other languages as they exist (`@de`, `@ru`). Types and
materials use `skos:prefLabel`, persons `foaf:name`, publications
`dcterms:title` (and, translated, an English `rdfs:label`: see Literature). Helper nodes (identifiers, type assignments, time-spans,
sampling events, measurements, geometries) need no label: the website names
them from their context.

## Core patterns

### Objects
```turtle
:spearhead_1 a crm:E22_Human-Made_Object ;
    rdfs:label "Spearhead 1"@en ;
    crm:P1_is_identified_by :spearhead_1_id ;          # E42_Identifier, never a literal
    crm:P2_has_type aat:300037118 ;                    # REQUIRED shortcut
    crm:P45_consists_of aat:300241441 ;                # material shortcut (warning if missing)
    crm:P41i_was_classified_by :assign_spearhead_1_type ;  # optional full assignment
    crm:P46_is_composed_of :spearhead_1_blade ;        # physical parts
    crm:P70i_is_documented_in <https://doi.org/...> .  # source (warning if missing)

:spearhead_1_id a crm:E42_Identifier ; crm:P190_has_symbolic_content "T1 2*, y37" .

:assign_spearhead_1_type a crm:E17_Type_Assignment ;
    crm:P41_classified :spearhead_1 ;
    crm:P42_assigned aat:300037118 .
```
Types are `crm:E55_Type`, materials `crm:E57_Material`; both need a
`skos:prefLabel` and, if from AAT, `skos:inScheme aat:`.

**Converted finds** (LOD-AM/ingest#10, #14):
- The type is a concept of the **LOD-AM typology** (`/id/type/<uuid>`, `skos:Concept` in
  `:typology`, labels en/de). Its hierarchy is `skos:broader`: type → type group (e.g. daggers)
  or class (`find_character`, e.g. daggers and other blades); group → broader group or class.
  Each level carries `skos:closeMatch` / `skos:broadMatch` → AAT where AAT has a concept.
- `crm:P2_has_type` names **only the local type**; AAT is reached only through the type's
  `skos:closeMatch` / `skos:broadMatch` (owner, #28). Queries by AAT type go through the match
  (`queries/find-objects-by-aat-match.rq`).
- Identifiers are `E42_Identifier`s with a local type (`data/vocab/finds.ttl`):
  `:old_identifier` (the number the source publication gives the find, database column
  `find_no_reported`; only where the source has one) and `:drawing_number` (the number of the
  drawing in the publication). Internal database ids are never published (LOD-AM/planning#27).
- **Object name as reported** (LOD-AM/planning#108): the name the source publication prints for the
  object, unchanged and in its language ("Нож", "Spear-head"; database column `find.type_as_reported`).
  It is an `E41_Appellation` with `crm:P2_has_type :object_name_as_reported`, attached with
  `crm:P1_is_identified_by`; at most one per find. It is not a type: `crm:P2_has_type` of the find
  stays the LOD-AM typology, so a reader sees where the assigned type departs from the source. None
  if the publication gives no name, or if it is not recorded yet.
  ```turtle
  :knife_356 crm:P2_has_type :type_201 ;                      # assigned by LOD-AM: dagger
      crm:P1_is_identified_by :knife_356_object_name_as_reported .
  :knife_356_object_name_as_reported a crm:E41_Appellation ;
      crm:P2_has_type :object_name_as_reported ;
      crm:P190_has_symbolic_content "Нож" .                   # as printed: knife
  ```
- Remarks of the source are a `crm:P3_has_note`. Labels name type, old identifier (if any) and
  site ("Flat axe, unspecified (no. 30-3, Arslantepe)", "Awl (Arslantepe)").
```turtle
:dagger_ARSL18 crm:P2_has_type :type_201 .                  # local type only
:type_201 a crm:E55_Type, skos:Concept ;
    skos:inScheme :typology ;
    skos:prefLabel "flat dagger or dagger, unspecified"@en ;
    skos:broader :dagger_blades ;                               # type group
    skos:broadMatch aat:300037058 .                             # daggers (weapons)
```

### Sites, features, places, periods
```turtle
:Arslantepe a crm:E27_Site ;
    rdfs:label "Arslantepe"@en ;
    crm:P2_has_type <https://pleiades.stoa.org/vocabularies/settlement> ;
    crm:P1_is_identified_by :Arslantepe_pleiades_id ;                  # Pleiades: an identifier, never owl:sameAs
    crm:P53_has_former_or_current_location :Arslantepe_location .

:Arslantepe_pleiades_id a crm:E42_Identifier ;
    crm:P2_has_type :pleiades_place_uri ;                              # E55_Type "Pleiades place URI"
    crm:P190_has_symbolic_content "https://pleiades.stoa.org/places/25078867" .

:Arslantepe_location a crm:E53_Place, geo:Feature ;                   # GeoSPARQL
    geo:hasGeometry :Arslantepe_location_geometry .
:Arslantepe_location_geometry a geo:Geometry ;
    geo:asWKT "POINT (38.3613 38.3821)"^^geo:wktLiteral .              # lon lat (CRS84)

:Palace_Hoard a crm:E25_Human-Made_Feature, crmarchaeo:A2_Stratigraphic_Volume_Unit ;
    rdfs:label "Palace Hoard"@en ;
    crm:P46i_forms_part_of :Arslantepe ;
    crm:P8i_witnessed <http://n2t.net/ark:/99152/p03wskdnzgc> .        # dating shortcut, see below

:spearhead_1 crmarchaeo:AP21i_is_contained_in :Palace_Hoard .     # object found in the feature

<http://n2t.net/ark:/99152/p03wskdnzgc> a crm:E4_Period ;
    skos:inScheme <http://n2t.net/ark:/99152/p03wskd> ;
    crm:P4_has_time-span :p03wskdnzgc_TIME_SPAN ;
    crm:P7_took_place_at wd:Q43 .
:p03wskdnzgc_TIME_SPAN a crm:E52_Time-Span ;
    crm:P79_beginning_is_qualified_by "-2000" ;
    crm:P80_end_is_qualified_by "-1750" .
```
- **Name as reported** (LOD-AM/ingest#31): the name in the form the source publication uses,
  before normalisation, links the site to the literature. It is an `E41_Appellation` with
  `crm:P2_has_type :name_as_reported`, attached with `crm:P1_is_identified_by`; at most one per
  site. The labels carry the normalised names (`rdfs:label`, one per language).
  ```turtle
  :Arslantepe crm:P1_is_identified_by :Arslantepe_name_as_reported .
  :Arslantepe_name_as_reported a crm:E41_Appellation ;
      crm:P2_has_type :name_as_reported ;
      crm:P190_has_symbolic_content "Arslantepe" .
  ```
- **Location certainty** (LOD-AM/ingest#31): when the point is not the site itself, the site's
  place carries one local type, `crm:P2_has_type` → `:location_uncertain` (the source marks the
  name with "?"), `:location_vicinity` (near the named place) or `:location_area` (only an area is
  known; the point represents the area). No type = no restriction known. Concepts:
  `data/vocab/site-names-and-locations.ttl`.
- **Pleiades** is never `owl:sameAs`: that would merge Pleiades' statements with
  ours. The site carries the Pleiades URI as an `E42_Identifier`.
- **Geometry** is GeoSPARQL (`geo:hasGeometry` → `geo:Geometry` with one
  `geo:asWKT` typed `geo:wktLiteral`), which Fuseki's spatial index understands.
  `osgeo:` is no longer used (`make check` rejects it).
- **Finds in features:** a feature that contains finds is also a CRMarchaeo
  `A2_Stratigraphic_Volume_Unit` (a deposit: hoard, grave fill, layer; a kurgan as a
  whole is a coarse A2), so the object can be `crmarchaeo:AP21i_is_contained_in` it.
- **Finds without a feature** (#19): the object points to its site's place,
  `crm:P53_has_former_or_current_location` → the site's `E53_Place` (the same node that
  carries the geometry). "Finds from site X" therefore has two paths:
  `AP21i_is_contained_in/P46i_forms_part_of` or the shared place (`queries/find-objects-at-site.rq`).
  Parts of an object (`P46_is_composed_of`) need no context of their own.
- **Feature and site types** (#7): local SKOS concepts (`crm:E55_Type`, `skos:Concept`, labels
  en/de), from the database's `site_interpretation` (kurgan, grave, layer, excavation unit …),
  linked with `crm:P2_has_type`. Where AAT has a fitting concept, the local type carries
  `skos:closeMatch` or `skos:broadMatch` → the AAT concept (`:hoard skos:closeMatch aat:300195474`).
- **Features within features** (LOD-AM/ingest#8): a grave in a kurgan `crm:P46i_forms_part_of`
  the kurgan **and** the site (both stated, no inference). A kurgan known only from its graves
  is a feature of its own, without finds and without dating.
- **Dating** a feature (or a site, when there is no real feature) uses the
  shortcut `crm:P8i_witnessed` → period. We don't model deposition events.
  A context whose period is **not known** (the database's phase "unknown period") has no
  `crm:P8i_witnessed` (owner, 2026-12-22, LOD-AM/planning#109): "unknown" is not a period, and as one it would say
  that all undated finds belong to the same.
- **Local periods** (until they are in PeriodO, LOD-AM/ingest#7), modelled the way PeriodO
  organises them (LOD-AM/ingest#17):
  - a **phase** is a `crm:E4_Period` (`/id/period/<uuid>`, labels en/de) with an `E52_Time-Span`
    (`P79`/`P80` in years BC as `"-2800"`) and `skos:inScheme` its **chronology system**, a
    `skos:ConceptScheme` (`/id/chronology/<uuid>`) that stands for the source (one PeriodO
    collection per source) and names it with `dcterms:source` → the publication (owner,
    2026-11-19; PeriodO uses `dcterms:source` for a collection's source);
  - a **culture** is an `E4_Period` too (`/id/culture/<uuid>`) that `crm:P9_consists_of` its
    phases; each phase `crm:P9i_forms_part_of` at most one culture (both stated). A phase with years but no
    known culture (e.g. "Early Bronze Age (Georgia), not dated closer") has none (owner, 2026-12-23): "unknown"
    is not a culture, as it is not a period;
  - a context (feature, or site without a feature) `crm:P8i_witnessed` its **phase** only; the
    culture, if known, follows from the phase;
  - a phase that is, or is dated by, a **PeriodO period** (the database's `period.periodo_id`) carries
    `skos:closeMatch` → its ARK `http://n2t.net/ark:/99152/p0…`, one per PeriodO period, the way local types
    match AAT (owner, 2026-12-19, LOD-AM/planning#74). Never `owl:sameAs`: that would merge PeriodO's
    statements with ours. A phase dated by two PeriodO periods (e.g. Middle Bronze Age 1 and 2) matches both.
  - a phase's **remark** (the database's `period.remarks`, owner, 2026-12-19, LOD-AM/planning#74) is a
    `crm:P3_has_note` on the phase, as the remarks of finds and analyses: one plain string, no language tag. It
    says how the dates were derived where the source does not give them as they stand (e.g. an intermediate phase
    calculated by LOD-AM from two ranges) or what limits them, and is shown on the phase's page.
  ```turtle
  :arslantepe_periods a skos:ConceptScheme ;
      skos:prefLabel "Arslantepe periods"@en ;
      dcterms:source <https://w3id.org/lod-am/id/pub/<uuid>> .   # the chronology's source (a publication)

  :Arslantepe_VIA a crm:E4_Period ;
      rdfs:label "Arslantepe VIA"@en ;
      skos:inScheme :arslantepe_periods ;                      # chronology system
      crm:P9i_forms_part_of :northern_mesopotamian_late_chalcolithic ;
      skos:closeMatch <http://n2t.net/ark:/99152/p0m64tdczcn> ;   # PeriodO: EAMENA "Chalcolithic, Late 5"
      crm:P4_has_time-span :Arslantepe_VIA_time_span .

  :petrovka_sintashta_intermediate a crm:E4_Period ;
      rdfs:label "Petrovka-Sintashta (intermediate phase)"@en ;
      skos:inScheme :after_molodin2014 ;
      crm:P9i_forms_part_of :petrovka_sintashta ;
      crm:P3_has_note "Intermediate phase calculated by LOD-AM: the late third of …, both after Molodin et al. 2014, Fig. 2." ;
      crm:P4_has_time-span :petrovka_sintashta_intermediate_time_span .
  ```

### Analytics
```turtle
:sampling_ARSL31A a crmsci:S2_Sample_Taking ;            # sampling event (no label needed)
    crmsci:O3_sampled_from :spearhead_1_blade ;          # the object, or the part sampled
    crmsci:O5_removed :sample_ARSL31A .

:sample_ARSL31A a crmsci:S13_Sample, afm:AFM_0001099 ;   # the AFO material class only on samples
    rdfs:label "Sample from Spearhead 1 Blade (ARSL31A)"@en .

:ARSL31A a afp:AFP_0000527, crm:E7_Activity ;            # spectrometry + CRM activity
    crm:P14_carried_out_by :sapienza_lab ;              # crm:E74_Group, owl:sameAs ROR
    crm:P70i_is_documented_in <https://doi.org/...> ;
    afx:AFX_0000399 :sample_ARSL31A ;                   # has input   (REQUIRED)
    afx:AFX_0000395 :Cu_measurement .                   # has output  (REQUIRED)

:Cu_measurement a afr:AFR_0002099 ;                      # mass fraction
    afx:AFX_0002816 chebi:28694 ;                       # quantifies copper atom: exactly one
    qudt:numericValue "97"^^xsd:decimal ;               # xsd:decimal
    qudt:unit unit:PERCENT .                            # QUDT IRI, never a string
```
- An analysis carries `dcterms:identifier` = the number the publication gives it (lab or
  analysis number, database column `analysis_no_reported`), and its label and its sample's label
  name that number ("Chemical analysis ARSL 12 of …"). Where the publication gives none, there is
  no identifier and the labels have no number ("Chemical analysis of …"); internal database ids
  are never published (owner, LOD-AM/planning#27). Remarks of the source are a `crm:P3_has_note`
  on the analysis, as for finds.
- Element values in wt % are **mass fractions** (`afr:AFR_0002099`).
  `afr:AFR_0002036` (concentration) is only for real concentrations (e.g. ppm in solution).
- Objects are not typed with an AFO material class; `afm:AFM_0001099` (chemical
  mixture) is on the sample. The object's material is `crm:P45_consists_of`.
- **Surface and corrosion** (LOD-AM/planning#128, owner 2026-12-27): a measurement that doesn't give the composition of
  the metal says so on its sample, with a local type (`data/vocab/measured-material.ttl`):
  ```turtle
  :sample_knife_356_surface a crmsci:S13_Sample, afm:AFM_0001099 ;
      rdfs:label "Sample from Flat dagger …"@en ;
      crm:P2_has_type :measured_surface .
  ```
  `:measured_surface` = measured on the uncleaned, corroded, tinned or enriched surface (most portable XRF in museums);
  `:measured_corrosion` = the corrosion product itself, or an object corroded through. At most one of them. A sample without
  a type is metal, or the publication doesn't say. Whoever compares compositions leaves both out
  (`queries/find-metal-compositions.rq`).
- **Lead isotope ratios** (mass spectrometry `afp:AFP_0001427`):
  ```turtle
  :ARSL18_pb207_206 a afr:AFR_0002368 ;     # analyte molar ratio
      afx:AFX_0002816 wd:Q18883443 ;          # quantifies lead-207 (numerator)
      afx:AFX_0001550 wd:Q18883438 ;          # has reference lead-206 (denominator)
      qudt:numericValue "0.8374"^^xsd:decimal .   # no qudt:unit: ratios are dimensionless
  ```
  Only ratios reported in the publication; any non-empty set per analysis. Nuclides are
  Wikidata items (lead-204 `Q18883429`, -206 `Q18883438`, -207 `Q18883443`, -208 `Q16670466`):
  ChEBI has only lead-207 and AFO has no nuclides.

Values reported only as an upper limit, usually the detection limit, carry the limit on the measurement *instead of*
`qudt:numericValue` (LOD-AM/planning#97): `afx:AFX_0000675` (maximum value exclusive) for "< 0.001 %",
`afx:AFX_0000676` (maximum value inclusive) for "≤ 0.001 %", an `xsd:decimal` in the measurement's unit:
```turtle
:Pb_measurement a afr:AFR_0002099 ;                     # mass fraction
    afx:AFX_0002816 chebi:25016 ;                       # quantifies lead atom
    afx:AFX_0000675 "0.001"^^xsd:decimal ;              # maximum value exclusive: printed "<0.001"
    qudt:unit unit:PERCENT .
```
(Until 2026-12-21: `afx:AFX_0000331 [ qudt:numericValue … ]`, the object property *maximum* with a blank node; the
converter cannot write a blank node with its value, and a named node would need a type and an IRI of its own.)
A cell printed with another marker (main component, traces, "> 20", "~ 0.3") has no measurement: neither a value
nor "not detected"; the marker stays in the analysis note.

**Not detected** (#21): the element was looked for but not found, and no detection limit
is known. Same measurement node, but no value; it carries the local type `:not_detected`
(`data/vocab/measurement-status.ttl`) and is also a `crm:E54_Dimension`, so
`crm:P2_has_type` is used within its domain (AFO has no term for "not detected"):
```turtle
:Bi_measurement a afr:AFR_0002099, crm:E54_Dimension ;   # mass fraction
    afx:AFX_0002816 chebi:33301 ;                       # quantifies bismuth atom
    crm:P2_has_type :not_detected ;
    qudt:unit unit:PERCENT .
```
A measurement has **exactly one** of: `qudt:numericValue`, an upper limit (`afx:AFX_0000675` or
`afx:AFX_0000676`), or `crm:P2_has_type :not_detected`. An element that was *not analysed* gets no
measurement at all. Never write `0` for "not detected".

### Statistical analyses
A **run** of an R analysis in [LOD-AM/analyses](https://github.com/LOD-AM/analyses) on released
data is a PROV-O activity (LOD-AM/planning#49; PROV-O is also what nanopublications use for
provenance, #51). Runs are written by the analyses repo (`/id/run/<uuid>`, helper nodes
`/id/run/<uuid>/input` and `/id/run/<uuid>/association`); the example keeps readable names.
```turtle
:run_example a prov:Activity ;
    rdfs:label "Summary statistics of …"@en ;               # REQUIRED, as for main resources
    dcterms:description "What the run asked."@en ;
    prov:used :run_example_input ;                         # exactly one input collection
    prov:generated <https://github.com/LOD-AM/analyses/blob/<commit>/results/summary.csv> ;
    prov:wasAssociatedWith :person_1, mardi:Q56805 ;       # shortcuts (no inference)
    prov:qualifiedAssociation :run_example_association, :run_example_software ;
    prov:endedAtTime "2026-11-27T15:30:00Z"^^xsd:dateTime .

:run_example_association a prov:Association ;
    prov:agent :person_1 ;                                 # foaf:Person
    prov:hadPlan <https://github.com/LOD-AM/analyses/blob/<commit>/R/summary.R> ,  # code at a commit
        mardi:Q7271028 .                                   # MaRDI method: arithmetic mean

:run_example_software a prov:Association ;
    prov:agent mardi:Q56805 .                              # MaRDI software: R

<https://github.com/LOD-AM/analyses/blob/<commit>/R/summary.R> a prov:Plan .
mardi:Q7271028 a prov:Plan .
mardi:Q56805 a prov:SoftwareAgent .

:run_example_input a prov:Collection ;                     # the analysed records (#50)
    prov:hadMember :analysis_1, :analysis_2 ;              # every one of them, nothing else
    prov:wasDerivedFrom <https://doi.org/10.5281/zenodo.24697172> ;   # the data release (#48)
    dcterms:source <https://github.com/LOD-AM/analyses/blob/<commit>/queries/summary.rq> .  # the query

<https://doi.org/10.5281/zenodo.24697172> a prov:Entity ;
    rdfs:label "LOD-AM release 0.2.2"@en ;
    dcterms:identifier "ddcad036…" .                       # sha256 of the release manifest
```
- **The data release** is the **version DOI** of the website release on Zenodo (not the concept
  DOI, which moves), as `prov:wasDerivedFrom` of the input. Its `dcterms:identifier` is the
  sha256 of the release's `manifest.json` (the pipeline's `manifest_sha256`; the website release
  carries the file as `data/release-manifest.json`), so DOI and data can be matched. There is
  no LOD-AM IRI for releases (owner, #48).
- **The analysed records** are the `prov:hadMember`s of the input collection: the LOD-AM records
  the run actually used, of any kind (finds, samples, analyses, sites …; owner, #50). Records the
  query selected but the code left out (outliers, missing values) are not members and are not
  listed: the query and the R code document them. `queries/find-runs-using-record.rq` finds the
  runs of a record.
- **The code** is the file of LOD-AM/analyses at the commit the run used
  (`https://github.com/LOD-AM/analyses/blob/<40-hex commit>/…`), as `prov:hadPlan`; the query
  that selected the records is the input's `dcterms:source`. Results are the files the run
  wrote in LOD-AM/analyses (`prov:generated`), not values in the RDF (owner, #49). Computed values appear only as results of a run, never as
  properties of a record (#52).
- **MaRDI** (the MaRDI knowledge graph; MathModDB and MathAlgoDB are part of it): the methods
  a run followed (algorithm, model, computational task, statistic) are further `prov:hadPlan`s of
  the person's association, next to the code; the software (R, R packages) is a MaRDI software
  item as the `prov:agent` of an association of its own, typed `prov:SoftwareAgent`, plus the
  `prov:wasAssociatedWith` shortcut (owner, #49). MaRDI IRIs are
  `https://portal.mardi4nfdi.de/entity/Q<n>` (prefix `mardi:`), only ids listed in
  [tools/mardi.tsv](tools/mardi.tsv), verified against the portal (`make verify-mardi`). R the
  software is `mardi:Q56805`, not `Q13519` (R the programming language).
- **The archive of a run** (owner, LOD-AM/planning#54): every published run gets a GitHub release
  from its tag `run-<uuid>`, and Zenodo archives it under a **version DOI**. The run record never
  changes; once the DOI exists, LOD-AM/analyses adds `runs/<name>-<uuid>.archive.ttl` next to it,
  linking each archived file to the archive with `dcterms:isPartOf` (as a chapter is part of its
  book):
  ```turtle
  <https://github.com/LOD-AM/analyses/blob/run-<uuid>/results/summary.csv>
      dcterms:isPartOf <https://doi.org/10.5281/zenodo.24698189> .       # the result
  <https://github.com/LOD-AM/analyses/blob/<commit>/analyses/x/analysis.R>
      dcterms:isPartOf <https://doi.org/10.5281/zenodo.24698189> .       # the code
  <https://doi.org/10.5281/zenodo.24698189> a prov:Entity ;
      rdfs:label "LOD-AM analyses, run <uuid>"@en .
  ```
  The GitHub IRIs resolve at once; the DOI is the lasting name. Only version DOIs, never the
  concept DOI (which moves to the latest release).
- Records stay CRM/AFO-typed: they are used as `prov:Entity` without being typed so, and
  `make check` checks PROV-O terms for existence, not their domains and ranges.

### Statements
Scientific statements and arguments about records, runs and publications are **nanopublications**
the owner writes with Nanodash (owner, 2026-11-28, LOD-AM/planning#51), with the existing template
"Discourse contribution" (`https://w3id.org/np/RAviXo8yYqCIoOn6gcgHXyJKDjmWoO9CndMTpcSn5xX0c`, the
current version on 2026-11-30). LOD-AM **mints no IRIs** for them and **writes none of their triples**:
it mirrors the owner's current statements as published, so they can be queried with the records.
```turtle
# assertion graph of the nanopublication, as published
<https://w3id.org/np/RA…/statement> a schema:Statement , sio:SIO_000284 ;   # optional subtype: hypothesis
    rdf:value "The statement as text."^^xsd:string ;                        # exactly one
    schema:about :ARSL31A ;                              # 0..n: what it is about (LOD-AM IRIs, w3id)
    schema:about wd:Q637254 ;                            # 0..n: topics (Wikidata entity IRIs), here archaeometallurgy
    cito:citesAsEvidence <https://doi.org/10.5281/zenodo.24698189> ;   # 0..n: evidence (a run's version DOI)
    cito:disagreesWith <https://w3id.org/np/RA…/statement> ;           # 0..1 stance toward another statement
    as:inReplyTo <https://w3id.org/np/RA…/statement> .                 # 0..1 reply

# from its publication info: only these four triples
<https://w3id.org/np/RA…> npx:introduces <https://w3id.org/np/RA…/statement> ;
    dcterms:created "2026-12-01T10:00:00Z"^^xsd:dateTime ;
    dcterms:creator <https://orcid.org/…> ;              # the owner's ORCID iD
    dcterms:license <https://creativecommons.org/licenses/by/4.0/> .   # CC BY 4.0 (owner, 2026-11-30)
```
- **IRIs**: the nanopublication `https://w3id.org/np/<RA…>` and its statement `…/statement` stay theirs;
  `schema:about` and the evidence use LOD-AM's w3id IRIs for records and the **version DOIs** of runs
  (LOD-AM/analyses) and data releases (owner, 2026-11-28). Statements are written only after the
  w3id switch (#53) and the stable publication IRIs (#70), so they carry the final IRIs.
- **What a statement is about** (owner, 2026-12-12, LOD-AM/planning#70), all in the template's
  "is about" (`schema:about`), told apart by their namespace:
  - **records** by their w3id IRI, never by a page URL on `lod-am.net` (the shapes reject it), and
    only released records: their IRIs stay (see IRIs, Persistence) and they have a page;
  - **topics** as Wikidata items, by their entity IRI `http://www.wikidata.org/entity/Q…`, never
    `…/wiki/Q…` (`make check` rejects it). Each item goes into [tools/wikidata.tsv](tools/wikidata.tsv)
    (`make verify-wikidata`) **before** the statement is published: `make check` rejects any other, and
    the list gives the website its label without asking Wikidata. No LOD-AM topic IRIs (`:topic_…`): a
    statement stands on its own in the nanopublication network, and the topics vocabulary files the
    blog. A statement appears under a LOD-AM topic only through the topic's `skos:exactMatch`.
- **Evidence** (`cito:citesAsEvidence`): records, version DOIs of runs and releases, DOIs of
  publications; never a blog post. Statements are on the level of scientific publications and kept
  apart from the blog (owner, 2026-12-12); a post may discuss a statement, not the other way round.
- **Licence**: CC BY 4.0, like the rest of LOD-AM (owner, 2026-11-30; chosen in Nanodash's publication
  info before publishing, since a nanopublication can't be changed afterwards). The mirror only takes
  statements under it.
- **Terms**, as the template uses them (all checked by `make check`): `schema:Statement`, `schema:about`
  (schema.org 30.1); the optional subtypes `sio:SIO_000259` argument, `sio:SIO_000284` hypothesis,
  `sio:SIO_001394` evidence (SIO 1.62); `cito:citesAsEvidence` and the stances (43 CiTO properties, e.g.
  `cito:agreesWith`, `cito:disagreesWith`, `cito:extends`); `as:inReplyTo` (ActivityStreams 2.0);
  `npx:introduces` (defined in the nanopublication network, see `tools/check_terms.py`).
- **Mirrored as published**: nothing is added, changed or merged into the records; a page shows the
  statement and links to its nanopublication. Only **current** statements: a newer version supersedes
  one, a retraction withdraws it, and both count only when signed with the same key as the original,
  so the mirror selects by the owner's signing key, not only by ORCID iD.
- **Where the mirror lives** (a daily loader into its own named graph in the triplestore, or the website
  build) is open until the first statements exist (LOD-AM/planning#51).
- Query: `queries/find-statements-about-record.rq`. The example's statement is illustrative and its
  nanopublication IRI is not real.

### Literature
```turtle
<https://w3id.org/lod-am/id/pub/a19c5161-a91f-44de-9ea2-0cbd1c3b2560> a fabio:JournalArticle, crm:E31_Document ;
    dcterms:title "..." ;                                # REQUIRED
    dcterms:identifier "hauptmann2002chemical" ;         # the citation key
    dc:creator "Hauptmann, Andreas; Schmitt-Strecker, Sigrid; Begemann, Friedrich; Palmieri, Alberto M" ;
    fabio:hasPublicationYear "2002"^^xsd:gYear ;
    prism:doi "10.3406/paleo.2002.4745" ;                # a value, not the IRI
    prism:publicationName "Paléorient" ;                 # the journal, as text
    prism:startingPage "43" ; prism:endingPage "69" .
```

**Converted literature** (LOD-AM/ingest#12, #14): the FaBiO records come from the owner's
public Zotero group (https://www.zotero.org/groups/6765723/lod-am/library), one per entry of
the database's `literature` table, matched by the citation key.
- IRI: `/id/pub/<uuid>` for every publication, with or without a DOI (owner, 2026-12-12,
  LOD-AM/planning#70). The uuid is the `literature` row's `id_uuid`, minted once and stored. The DOI
  (`prism:doi`) and the citation key (`dcterms:identifier`) are values, never part of the IRI: a key
  can be corrected and a DOI can turn up later. A book chapter's book hangs below the chapter,
  `/id/pub/<uuid>/book`.
- Class by Zotero item type: `journalArticle` → `fabio:JournalArticle`, `book` → `fabio:Book`,
  `bookSection` → `fabio:BookChapter` (`dcterms:isPartOf` its `fabio:Book`), `thesis` →
  `fabio:Thesis`, `conferencePaper` → `fabio:ConferencePaper`, `preprint` → `fabio:Preprint` (a
  preprint counts as a publication; owner, 2026-12-22, LOD-AM/planning#109), `dataset` →
  `fabio:Dataset` (an online database cited as a source, e.g. of a chronology system); always also
  `crm:E31_Document`.
- `dcterms:title` (required), `dcterms:identifier` = the citation key, `fabio:hasPublicationYear`,
  `prism:doi`, `prism:startingPage` / `prism:endingPage` (else `prism:pageRange`), `prism:volume`,
  `prism:issueIdentifier`, `prism:isbn`, `dcterms:publisher` (a string, as in Zotero).
- **English titles** (owner, 2026-12-24): `dcterms:title` is the title as published, in its own language and
  script, and never replaced. A publication whose title is in Cyrillic or Georgian script also gets one English title,
  tagged `@en`, whose property says where it comes from:
  - `dcterms:alternative`: the **publisher's own** English title (printed in the publication or registered with
    its DOI), capitals set in sentence case.
  - `rdfs:label`: a **translation made for LOD-AM**, a label like that of the other records and not a title of the
    publication. Never both: when the publisher's title turns up, it replaces the translation.
  Stored in Zotero's field "Extra", one line each: `English title: …` (publisher) and
  `English title (translated for LOD-AM): …`. A line that still says `(translated for LOD-AM, please check)` has not
  been checked by the owner and is not converted. Query: `queries/find-english-titles.rq`.
- **Authors and editors are text** (owner, 2026-12-12, planning#70): authors `dc:creator`, editors
  `dc:contributor` (of a chapter: on its book), Dublin Core 1.1, **one string each** in Zotero's order:
  `Family, Given; Family, Given` (a name Zotero keeps in one field as it is). Zotero's "others" becomes
  a final `et al.`. Articles need their authors. Literature has no person resources (no `foaf:Person`,
  no `dcterms:creator`, whose range is an agent, not text): who wrote several publications is not
  modelled until LOD-AM has enough sources to make it worth it.
- **The journal is text**: `prism:publicationName` on the article, Zotero's journal title as it is
  (no `fabio:Journal` resources; a missing one is a warning).
- Finds and analyses cite their publication with `crm:P70i_is_documented_in`.

### Topics
A small SKOS vocabulary of subjects for the field LOD-AM works in (`data/vocab/topics.ttl`,
scheme `:topics`, concepts `:topic_<name>`), used to tag blog posts on lod-am.net.
- Each topic has `skos:prefLabel` in English and German and sits in a hierarchy (`skos:broader`;
  five top concepts: archaeology, Linked Data, research data management, digital humanities,
  self-hosting).
- Topics match **Wikidata** (not AAT): `skos:exactMatch` (same meaning), `skos:closeMatch`
  (near) or `skos:broadMatch` (Wikidata only has something broader). Every item is in
  `tools/wikidata.tsv`. No match where Wikidata's item means something else (e.g. its
  "provenance" is ownership history, not raw-material provenance).
- Sites and other records of the data are not topics: link the record itself.

## Linking the parts

| From | Property | To |
|---|---|---|
| sampling | `crmsci:O3_sampled_from` | object or part |
| sampling | `crmsci:O5_removed` | sample |
| analysis | `afx:AFX_0000399` (has input) | sample |
| analysis | `afx:AFX_0000395` (has output) | measurement |
| object / type / analysis | `crm:P70i_is_documented_in` | publication |
| feature | `crm:P46i_forms_part_of` | site |
| feature / site | `crm:P8i_witnessed` | phase (period) |
| phase | `crm:P9i_forms_part_of` / `skos:inScheme` | culture / chronology system |
| chronology system | `dcterms:source` | publication of the chronology |
| feature (grave) | `crm:P46i_forms_part_of` | the kurgan (and the site) |
| site / feature | `crm:P2_has_type` | local type (`skos:closeMatch` / `skos:broadMatch` → AAT) |
| site | `crm:P1_is_identified_by` | `E42_Identifier` (Pleiades URI) |
| place | `geo:hasGeometry` | `geo:Geometry` |
| object | `crmarchaeo:AP21i_is_contained_in` | feature (also `crmarchaeo:A2_Stratigraphic_Volume_Unit`) |
| object without feature | `crm:P53_has_former_or_current_location` | the site's place (`E53_Place`) |
| measurement "not detected" | `crm:P2_has_type` | `:not_detected` |
| site | `crm:P1_is_identified_by` | `E41_Appellation` typed `:name_as_reported` |
| object | `crm:P1_is_identified_by` | `E41_Appellation` typed `:object_name_as_reported` |
| place | `crm:P2_has_type` | location certainty (`:location_uncertain`, `:location_vicinity`, `:location_area`) |
| ratio | `afx:AFX_0002816` / `afx:AFX_0001550` | numerator / denominator nuclide |
| run | `prov:used` | input collection (`prov:Collection`) |
| input collection | `prov:hadMember` | each analysed record |
| input collection | `prov:wasDerivedFrom` | data release (version DOI) |
| run | `prov:qualifiedAssociation` → `prov:hadPlan` | the code at a commit; MaRDI methods |
| run | `prov:qualifiedAssociation` → `prov:agent` | the person; MaRDI software (`prov:SoftwareAgent`) |
| result / code / query of a run | `dcterms:isPartOf` | its Zenodo archive (version DOI) |

## Modelling scope

- **Minimal events:** only analysis and sampling events, and runs of statistical analyses
  (PROV-O). No excavation, conservation, movement or ownership events.
- **No inference:** the triplestore has reasoning off, so state what queries
  need explicitly (shortcuts *and* full paths where both are used).
- **No external ontology/vocabulary dumps** in the repo. Reference them and
  fetch them for checks (`make fetch`). Converter output for terms we actually
  use goes in `data/`.

Undecided points are tracked in [docs/open-questions.md](docs/open-questions.md).
