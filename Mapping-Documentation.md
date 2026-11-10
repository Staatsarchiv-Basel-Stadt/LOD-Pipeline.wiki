# Mapping Documentation - Staatsarchiv Basel-Stadt Linked Data Pipeline

This document describes how JSON source data is mapped to RDF triples.

## Overview

The pipeline uses a two-step process:
1. **XRM to CARML**: XRM (Expressive RDF Mapper) mappings are compiled into CARML
2. **CARML to RDF**: barnard59 executes the CARML mapping to produce RDF triples

### Technologies
- **XRM**: Expressive RDF Mapper (high-level mapping language)
- **CARML**: RDF Mapping Language (W3C standard based on R2RML)
- **barnard59**: Execution engine
- **JSONPath**: Query language for selecting JSON data

---

## Source Data Structure

The pipeline expects JSON files in the `input/` directory following the StABS archival database schema.

### Key JSON Fields → RDF Properties

| JSON Field | RDF Property | Datatype | Vocabulary |
|------------|--------------|----------|------------|
| ID_NR | Subject URI | - | - |
| SIGNATUR | rico:identifier | Literal | - |
| TITEL | rico:title | Literal (@ger) | - |
| STUFE | rico:hasRecordSetType | IRI | stabs-rst: |
| PARENT_ID_NR | rico:isDirectlyIncludedIn | IRI | - |
| ENTSTEHUNGSZEITRAUM | rico:expressedDate | Literal | - |
| created_start | rico:normalizedDateValue | xsd:date | - |
| created_end | rico:normalizedDateValue | xsd:date | - |
| LAUFMETER | rico:quantity | xsd:decimal | - |
| ARCHIVALIENART | stabs-rico:hasOrHadArchivalType | IRI | stabs-art: |
| files_are_public | - | - | - |
| STATUS_URHEBER_RECHT | rico:isAssociatedWithRule | IRI | stabs-crs: |
| PHYSISCHE_BESCHAFFENHEIT | rico:physicalCharacteristicsNote | Literal (@ger) | - |

---

## Mapping Architecture

```
mappings/
├── mapping.xrm          # Main mapping rules
├── sources.xrm          # Source data definitions (logical sources)
├── vocabs.xrm           # Vocabulary definitions
└── template-iris.xrm    # URI template definitions

src-gen/
└── mapping.carml.ttl    # Generated CARML mapping

pipelines/
└── main.ttl             # Pipeline configuration
```

---

## Logical Sources

Logical sources use **JSONPath** to select data subsets:

- `rr_base` - All records
- `rr_arc` - Archive level (ID_NR = 548575)
- `rr_abt` - Abteilung level
- `rr_fon` - Fonds level
- `rr_bes` - Bestand level
- `rr_ser` - Serie level
- `rr_dos` - Dossier level
- `rr_dok` - Document level
- `rr_full_date` - Records with date ranges
- `rr_crea_date` - Records with creation start dates
- `rr_end_date` - Records with creation end dates
- `rr_extent_*` - Records with various extent types
- `free_digital_inst` - Records with public digital instantiations
- `video_inst`, `film_inst` - Records with audiovisual instantiations
- `art_*`, `crt_*`, `fit_*` - Records with specific types
- `ag_desc`, `pl_desc` - Thesaurus descriptors

---

## Pipeline Processing

Configured in `pipelines/main.ttl` using barnard59:

1. **Read File**: Read input JSON
2. **CARML Service**: Apply CARML mapping
3. **Serialize**: Convert to N-Triples
4. **Write File**: Write output

### Running the Pipeline
```bash
npm install
npm run start
```

---

## Example Mappings

### Simple Record
**JSON Input**:
```json
{"ID_NR": "12345", "SIGNATUR": "StABS A 1.1", "TITEL": "Verwaltungsakten"}
```

**RDF Output**:
```turtle
<https://ld.bs.ch/ais/Record/12345> a rico:RecordResource ;
  rico:identifier "StABS A 1.1" ;
  rico:title "Verwaltungsakten"@ger .
```

### Hierarchical Relationship
**RDF Output**:
```turtle
<https://ld.bs.ch/ais/Record/12345> 
  rico:isDirectlyIncludedIn <https://ld.bs.ch/ais/Record/1234> .

<https://ld.bs.ch/ais/Record/1234> 
  rico:directlyIncludes <https://ld.bs.ch/ais/Record/12345> .
```

### Record with Dates
**RDF Output**:
```turtle
<https://ld.bs.ch/ais/Record/12345> 
  rico:isAssociatedWithDate <https://ld.bs.ch/ais/Record/12345/Date> .

<https://ld.bs.ch/ais/Record/12345/Date> a rico:Date ;
  rico:expressedDate "1950-1960" ;
  rico:hasBeginningDate <https://ld.bs.ch/ais/1950-01-01> ;
  rico:hasEndDate <https://ld.bs.ch/ais/1960-12-31> .

<https://ld.bs.ch/ais/1950-01-01> a rico:Date ;
  rico:normalizedDateValue "1950-01-01"^^xsd:date .
```

---

*See [Data-Model-Overview](Data-Model-Overview) for the big picture*
*See [Class-Documentation](Class-Documentation) for class details*
