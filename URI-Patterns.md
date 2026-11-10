# URI Patterns - Staatsarchiv Basel-Stadt Linked Data Model

This document describes the URI patterns used to identify entities in the Staatsarchiv Basel-Stadt linked data model.

## Overview

All entities use **persistent, dereferenceable URIs** following consistent patterns.

### Base Domain
```
https://ld.bs.ch/
```

### General Pattern
```
https://ld.bs.ch/ais/{EntityType}/{Identifier}
```

---

## Entity URI Patterns

### Record Resources
- **Main Record**: `https://ld.bs.ch/ais/Record/{ID_NR}`
- **DLS Backlink**: `https://dls.staatsarchiv.bs.ch/records/{ID_NR}` (via `rdfs:seeAlso`)

### Dates
- **Record Date**: `https://ld.bs.ch/ais/Record/{ID_NR}/Date`
- **ISO Date**: `https://ld.bs.ch/ais/{date_value}` (e.g., `1950-01-01`)

### Extents
- **Linear Meters**: `https://ld.bs.ch/ais/Record/{ID_NR}/Extent/linear-meters`
- **Duration**: `https://ld.bs.ch/ais/Record/{ID_NR}/Extent/duration`
- **Number of Units**: `https://ld.bs.ch/ais/Record/{ID_NR}/Extent/number-of-units`
- **Number of Files**: `https://ld.bs.ch/ais/Record/{ID_NR}/Extent/number-of-files`
- **Data Volume**: `https://ld.bs.ch/ais/Record/{ID_NR}/Extent/volume-of-data`
- **Approximate**: `https://ld.bs.ch/ais/Record/{ID_NR}/Extent/extent-approximative`

### Identifiers
- **Old Reference**: `https://ld.bs.ch/ais/Record/{ID_NR}/Old-Reference/{value}`
- **Former Reference**: `https://ld.bs.ch/ais/Record/{ID_NR}/Former-Reference/{value}`
- **Former StABS Reference**: `https://ld.bs.ch/ais/Record/{ID_NR}/Former-StABS-Reference/{value}`

### Instantiations
- **Digital**: `https://ld.bs.ch/ais/Instantiation/{ID_NR}-fr01`
- **Video**: `https://ld.bs.ch/ais/Instantiation/{ID_NR}-vi01`
- **Film**: `https://ld.bs.ch/ais/Instantiation/{ID_NR}-fi01`
- **Analogue**: `https://ld.bs.ch/ais/Instantiation/{ID_NR}-an01`

### Files and Storage
- **File**: `https://ld.bs.ch/ais/File/{identifier}`
- **Storage Location**: `https://ld.bs.ch/ais/File/{identifier}/Location`
- **Content Location**: `https://sos-ch-dk-2.exo.io/hfp-stabs-dls/{s3_path}{original_filename}`

### IIIF and Manifests
- **Manifest**: `https://dls.staatsarchiv.bs.ch/api/records/manifest/?identifier={identifier}`
- **Viewer**: `https://dls.staatsarchiv.bs.ch/records/{ID_NR}/{identifier}/preview`

### Other Entities
- **Agent**: `https://ld.bs.ch/ais/Agent/{identifier}`
- **Place**: `https://ld.bs.ch/ais/Place/{identifier}`
- **Event**: `https://ld.bs.ch/ais/Event/{identifier}`
- **Date**: `https://ld.bs.ch/ais/Date/{identifier}`
- **Rule**: `https://ld.bs.ch/ais/Rule/{identifier}`
- **Bibliographic Resource**: `https://ld.bs.ch/ais/Record/{ID_NR}/BibliographicResource`

---

## URI Design Principles

1. **Persistence** - URIs never change or get reused
2. **Dereferenceability** - All URIs resolve to RDF descriptions
3. **Opacity** - Structure shouldn't be parsed for meaning
4. **Hierarchy** - URIs reflect relationships where appropriate
5. **Uniqueness** - Each entity has a unique URI
6. **Cool URIs** - "Cool URIs don't change"

---

*See [Data-Model-Overview](Data-Model-Overview) for the big picture*
*See [Class-Documentation](Class-Documentation) for class details*
