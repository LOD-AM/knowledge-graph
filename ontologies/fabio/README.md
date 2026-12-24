# FaBiO in LOD-AM

## Purpose
Bibliographic description of the publications our data comes from. FaBiO
supplies the classes; properties come from Dublin Core and PRISM, as in the
other SPAR ontologies. `make check` rejects FaBiO terms that don't exist.

## Terms we use
| Term | Use |
|---|---|
| `fabio:JournalArticle`, `fabio:Book`, `fabio:BookChapter`, … (+ `crm:E31_Document`) | publications, IRI `/id/pub/<uuid>` |
| `fabio:hasPublicationYear` (`xsd:gYear`) | year |
| `dcterms:title`, `dcterms:publisher`, `dcterms:identifier` | title, publisher, citation key |
| `dcterms:alternative`, `rdfs:label` (`@en`) | English title: the publisher's own, or a translation made for LOD-AM |
| `dc:creator`, `dc:contributor` (DC 1.1) | authors, editors: one string each, in order |
| `prism:publicationName` | the journal, as text |
| `prism:doi`, `prism:startingPage`, `prism:endingPage` | DOI (a value, not the IRI), pages |

> `fabio:hasAuthor`, `fabio:hasPublicationDate`, `fabio:hasDOI`,
> `fabio:hasPageStart/End` and `fabio:Person` **do not exist** in FaBiO.

Every publication, with or without a DOI, is `https://w3id.org/lod-am/id/pub/<uuid>`; no person or
journal resources (LOD-AM/planning#70, CONVENTIONS.md "Literature").

## Linking to archaeological data
Objects, types and analyses point to the publication with
`crm:P70i_is_documented_in`. That's why each article is also a `crm:E31_Document`.

## Example
```turtle
<https://w3id.org/lod-am/id/pub/a19c5161-a91f-44de-9ea2-0cbd1c3b2560> a fabio:JournalArticle, crm:E31_Document ;
    dcterms:title "Chemical composition and lead isotopy of metal objects ..." ;
    dc:creator "Hauptmann, Andreas; Schmitt-Strecker, Sigrid; Begemann, Friedrich; Palmieri, Alberto M" ;
    fabio:hasPublicationYear "2002"^^xsd:gYear ;
    prism:doi "10.3406/paleo.2002.4745" ;
    prism:publicationName "Paléorient" ;
    prism:startingPage "43" ; prism:endingPage "69" .

:spearhead_1 crm:P70i_is_documented_in <https://w3id.org/lod-am/id/pub/a19c5161-a91f-44de-9ea2-0cbd1c3b2560> .
```
