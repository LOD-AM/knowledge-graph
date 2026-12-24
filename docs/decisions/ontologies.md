# Ontology Decisions for LOD-AM Knowledge Graph

*How we chose CIDOC CRM, FABIO, and the Allotrope Framework for representing archaeological objects, scientific analytics, and literature in a unified RDF knowledge graph.*

> **Revision 2026-11-13:** The "key classes/properties" and integration links below were corrected after checking them against CIDOC CRM 7.1.3, AFO 2025/12 and FaBiO. Several of the original terms don't exist or were used outside their domain/range. The choices and the rationale are unchanged. The authoritative patterns are in [CONVENTIONS.md](../../CONVENTIONS.md).

---

## Core Decisions

### 1. CIDOC CRM for Archaeological Objects & Context

**Decision**: Use CIDOC CRM (ISO 21127:2023) as the foundation.

**Why**:
- International standard for cultural heritage information exchange
- Lingua franca of museum, archive, and library data integration
- Comprehensive coverage of cultural heritage documentation
- RDF/OWL native, works with Apache Jena Fuseki
- Large, active community with extensive documentation

**How we use it**:
- **Minimal event modeling**: Only model events essential to scientific analysis (analysis events, sampling events)
- **Skip**: Excavation, conservation, storage/movement, ownership transfer, exhibition events
- **Direct attributes**: Object types, materials, dimensions, discovery locations, current locations
- **Focus**: Objects and their scientific analysis context

**Key classes/properties** (details: [ontologies/cidoc-crm](../../ontologies/cidoc-crm/README.md)):
- `crm:E22_Human-Made_Object` (artefacts), `crm:E25_Human-Made_Feature` (features), `crm:E27_Site`
- `crm:E53_Place` (locations), `crm:E4_Period` / `crm:E52_Time-Span`
- `crm:E7_Activity` (analysis, sampling only)
- `crm:P2_has_type`, `crm:P45_consists_of` (material), `crm:P46_is_composed_of` (parts), `crm:P53_has_former_or_current_location`
- `crm:P70i_is_documented_in` (link to literature)

**Official**: https://cidoc-crm.org/

---

### 2. Allotrope Framework (AFO) for Scientific Analytics

**Decision**: Use Allotrope Framework Ontology (AFO) for natural scientific analytics.

**Why**:
- Designed specifically for analytical chemistry and materials science
- RDF/OWL native
- Covers measurements, units, techniques, instruments, samples
- Open-source and free to use
- Used by major pharmaceutical and materials science organizations

**How we use it**:
- **Direct linking**: sampling (CRMsci `S2_Sample_Taking`, `O3_sampled_from` object or part, `O5_removed` sample) → sample ← analysis (`afx:AFX_0000399` has input) → measurements (`afx:AFX_0000395` has output). The analysis is also a `crm:E7_Activity`, which connects the two models.
  *Update 2026-11-15 (knowledge-graph#6, #14):* objects are linked to the feature they were found in with CRMarchaeo 2.1.1 `AP21i_is_contained_in`; such features are also `A2_Stratigraphic_Volume_Unit`. Lead isotope ratios are `afr:AFR_0002368` (analyte molar ratio) with the numerator nuclide via *quantifies* and the denominator via *has reference*; the nuclides are Wikidata items because ChEBI has only lead-207 and AFO has none.
  *Update 2026-11-15 (knowledge-graph#2, #3):* the earlier object → sample link `afx:AFX_0001048` (contains) is defined for containers and their content, so a sampling event replaced it. CRMsci 3.2 is the CRMsci release for CRM 7.1.3; we use only its sampling terms. The AFO material class is on the sample only.
- **No formal mapping yet**: For prototype, we use direct links; formal OWL mappings can be added later
- **Focus**: Chemical composition, dating, material analysis results

**Key classes/properties** (details: [ontologies/afo](../../ontologies/afo/README.md)):
- `afr:AFR_0002099` (mass fraction, for wt %; *2026-11-15, #1*), `afr:AFR_0002036` (concentration, real concentrations only), `afp:AFP_0000527` (spectrometry), `afm:AFM_0001099` (chemical mixture, samples only)
- `afx:AFX_0002816` (quantifies), `afx:AFX_0000675` / `afx:AFX_0000676` (maximum value exclusive / inclusive)
  *Update 2026-12-21 (LOD-AM/planning#97):* upper limits ("<x", usually the detection limit; owner: "we should introduce a
  "below the detection limit" value now") are these datatype properties on the measurement, instead of the object
  property `afx:AFX_0000331` (maximum) with a blank node holding `qudt:numericValue`. The converter (Ontop) does not emit
  a blank node's own triples, and a named node would need an IRI and a type of its own. AFO's exclusive/inclusive pair
  also keeps "<" and "≤" apart.
- values and units via QUDT: `qudt:numericValue`, `qudt:unit unit:PERCENT`

**Official**: https://www.allotrope.org/ (namespaces `http://purl.allotrope.org/ontologies/...`)

---

### 3. FABIO for Literature Sources

**Decision**: Use FABIO (FRBR Aligned Bibliographic Ontology) for bibliographic references.

**Why**:
- Lightweight, FRBR-aligned ontology designed for practical bibliographic modeling
- Perfect for Zenodo-style literature references
- Simple structure without the complexity of full FRBRoo
- Handles legacy literature without DOIs using local identifiers
- Open and free to use

**How we use it**:
- **Primary level**: `fabio:Work` and its subclasses (e.g., `fabio:JournalArticle`) for literature sources
- **Legacy support**: Use local identifiers when DOIs are unavailable
- **Integration**: archaeological entities point to the literature via `crm:P70i_is_documented_in` (articles are also `crm:E31_Document`)

**Key classes/properties** (details: [ontologies/fabio](../../ontologies/fabio/README.md)):
- `fabio:JournalArticle`, `fabio:hasPublicationYear`
- `dcterms:title`; authors as one string `dc:creator`, the journal as text `prism:publicationName`
  (since 2026-12-12, LOD-AM/planning#70; before: `foaf:Person` and `fabio:Journal` resources)
- `prism:doi`, `prism:startingPage`, `prism:endingPage`
- English titles for titles in Cyrillic or Georgian script (owner, 2026-12-24): `dcterms:alternative` for the publisher's
  own, `rdfs:label` for a translation made for LOD-AM. Why two properties: the publication's own words and ours must
  stay apart, as with names as reported and labels elsewhere in the model. A second `dcterms:title` would make a
  translation look like a published title and return two rows wherever a query asks for the title.

**Official**: http://purl.org/spar/fabio/

---

### 4. PROV-O for Statistical Analysis Runs (owner, 2026-11-27)

**Decision**: A run of an R analysis on LOD-AM data is a `prov:Activity` (LOD-AM/planning#49). It
uses one `prov:Collection` of the analysed records (#50), taken from one data release, which is
the version DOI of the website release on Zenodo plus the sha256 of its manifest (#48).

**Why**:
- Scientific arguments about the data will be nanopublications (#51), whose provenance graph is
  PROV-O; runs in PROV-O can be cited from there without a mapping.
- CRMdig 4.0 was the alternative inside the CRM family, but its input property
  (`crmdig:L10_had_input`) only takes digital objects, so a run could not list the analysed finds,
  samples or analyses directly. `prov:hadMember` takes any entity.
- A Zenodo version DOI is already minted for every website release, archives the released data
  with it, and is citable; a release IRI of our own would add nothing.
- MathModDB (MaRDI) is no OWL vocabulary to import (it is part of the MaRDI Wikibase since
  2025), so runs link to MaRDI items by IRI, within PROV-O: methods as further plans
  (`prov:hadPlan`), software as `prov:SoftwareAgent` (owner, 2026-11-27). The CRM technique
  properties (`P32`, `P33`) would need the run to be a `crm:E7_Activity`, which LOD-AM reserves
  for chemical and isotope analyses.

- The archive of a run is linked afterwards (owner, 2026-11-27, LOD-AM/planning#54, option A):
  the DOI exists only once Zenodo has archived the release, after the run record is written, and
  run records never change. A separate file says that the run's files are `dcterms:isPartOf` the
  version DOI, the property LOD-AM already uses for a chapter in its book. Reserving the DOI
  beforehand (option B) would have needed a Zenodo token and upload code in the analyses.

**Official**: https://www.w3.org/TR/prov-o/ (checked against `prov-o-20130430.ttl`)

---

## Integration Approach

### Direct Links Between Ontologies

We use **direct property links** to minimize complexity for the prototype:

1. **Objects to Analytics**: sampling `crmsci:O3_sampled_from` object (or part) and `crmsci:O5_removed` sample; analysis `afx:AFX_0000399` (has input) sample
2. **Objects to Literature**: `crm:P70i_is_documented_in` (object/type → publication)
3. **Analytics to Literature**: `crm:P70i_is_documented_in` (analysis → publication)

### Minimal Event Modeling

Only model events that are **essential to scientific analysis**:
- Analysis events (`crm:E7_Activity`, additionally typed with an AFO process class such as `afp:AFP_0000527` spectrometry)
- Sampling events

Skip events that don't add value to our use cases (excavation, conservation, movement, etc.)

### Future Considerations

- **Formal mappings**: Create OWL mappings between CIDOC CRM and AFO when interoperability needs grow
- **Additional ontologies**: CRMsci, CRMarchaeo and GeoSPARQL are in use since (CONVENTIONS.md); PROV-O for analysis runs (section 4)
- **Scientific argumentation**: nanopublications, written with Nanodash and mirrored on lod-am.net
  (owner, 2026-11-27, LOD-AM/planning#51), instead of AMO or CRMinf. Template "Discourse contribution"
  (owner, 2026-11-28): its terms come from schema.org, SIO, CiTO and ActivityStreams. Since 2026-11-30
  `make check` checks them against pinned releases (schema.org 30.1, SIO 1.62, CiTO 2.9.2, AS 2.0) like
  PROV-O, so a mirrored statement or a query can't use a term these vocabularies lack. The template is
  used as it is: no LOD-AM terms, no LOD-AM IRIs for statements (CONVENTIONS.md "Statements").

---

## Architecture Overview

```
Core Layer (CIDOC CRM)
  Objects, Places, Minimal Events
  
Specialized Layer
  FABIO (Literature) | AFO (Analytics)
  
Integration Layer
  Direct links: afx contains / has input / has output, P70i_is_documented_in
```

---

## Resources

- **CIDOC CRM**: https://cidoc-crm.org/
- **FABIO**: http://purl.org/spar/fabio/
- **Allotrope Framework**: https://www.allotrope.org/
- **LOD-AM**: https://lod-am.net/