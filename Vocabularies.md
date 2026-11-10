# Vocabularies - Staatsarchiv Basel-Stadt Linked Data Model

This document provides detailed documentation for all controlled vocabularies used in the Staatsarchiv Basel-Stadt linked data model.

## Table of Contents

1. [Overview](#overview)
2. [Record Set Types (stabs-rst)](#record-set-types-stabs-rst)
3. [Archival Types (stabs-art)](#archival-types-stabs-art)
4. [Extent Types (stabs-ext)](#extent-types-stabs-ext)
5. [Carrier Types (stabs-crt)](#carrier-types-stabs-crt)
6. [Film Types (stabs-fit)](#film-types-stabs-fit)
7. [Identifier Types (stabs-idt)](#identifier-types-stabs-idt)
8. [Access Rules (stabs-acr)](#access-rules-stabs-acr)
9. [Copyright Status (stabs-crs)](#copyright-status-stabs-crs)
10. [Representation Types (stabs-rpt)](#representation-types-stabs-rpt)
11. [Thesaurus Types (stabs-tht)](#thesaurus-types-stabs-tht)

---

## Overview

Each vocabulary is a `skos:ConceptScheme` containing `skos:Concept` instances with labels, definitions, and matches to external vocabularies.

---

## Record Set Types (stabs-rst)

**Namespace**: `https://ld.bs.ch/RiC/vocabularies/recordSetTypes/`

Defines the hierarchical levels:

| Term | URI | Description | RiC-O Type |
|------|-----|-------------|------------|
| Archiv | `stabs-rst:Archiv` | Top-level collection | `ric-rst:Collection` |
| Abteilung | `stabs-rst:Abteilung` | Department | `ric-rst:Collection` |
| Fonds | `stabs-rst:Fonds` | Fonds | `ric-rst:Fonds` |
| Bestand | `stabs-rst:Bestand` | Series/Group | `ric-rst:Series` |
| Serie | `stabs-rst:Serie` | File series | `ric-rst:Series` |
| Dossier | `stabs-rst:Dossier` | File/Dossier | `ric-rst:File` |
| BibRes | `stabs-rst:BibRes` | Bibliographic resources | `ric-rst:Collection` |

**Hierarchy**: Archiv → Abteilung → Fonds → Bestand → Serie → Dossier

**Property**: `rico:hasRecordSetType`

---

## Archival Types (stabs-art)

**Namespace**: `https://ld.bs.ch/RiC/vocabularies/archivalTypes/`

Classifies the nature of archival materials:

| Code | URI | Label (de) | Label (en) | Wikidata |
|------|-----|------------|------------|----------|
| 10001 | `stabs-art:10001` | Akte | File | `wd:Q59221146` |
| 10002 | `stabs-art:10002` | Urkunde | Deed | `wd:Q196756` |
| 10003 | `stabs-art:10003` | Bild | Image | `wd:Q478798` |
| 10004 | `stabs-art:10004` | Plan | Plan | `wd:Q4006` |
| 10005 | `stabs-art:10005` | Bewegtbild (Film) | Moving Image | `wd:Q11424` |
| 10006 | `stabs-art:10006` | Tonaufzeichnung | Audio Recording | `wd:Q3302947` |
| 10007 | `stabs-art:10007` | Drucksache | Printed Matter | `wd:Q1261026` |
| 10099 | `stabs-art:10099` | Mikroform | Microform | `wd:Q830450` |
| 10101 | `stabs-art:10101` | Objekt | Object | `wd:Q337060` |
| 10188 | `stabs-art:10188` | Digitales Speichermedium | Digital Storage Medium | `wd:Q66221` |
| 13152 | `stabs-art:13152` | Plakat | Poster | `wd:Q429785` |
| 13161 | `stabs-art:13161` | Datei | Computer File | `wd:Q82753` |
| 13162 | `stabs-art:13162` | Netzressource | Web Resource | `wd:Q3427877` |

**Property**: `stabs-rico:hasOrHadArchivalType`

---

## Extent Types (stabs-ext)

**Namespace**: `https://ld.bs.ch/RiC/vocabularies/extentTypes/`

| Term | URI | Label | Unit | Description |
|------|-----|-------|------|-------------|
| Laufmeter | `stabs-ext:Laufmeter` | Running meters | `unit:M` | Physical shelf space |
| Anzahl | `stabs-ext:Anzahl` | Count | - | Number of units |
| Anzahl_Dateien | `stabs-ext:Anzahl_Dateien` | Number of files | - | Digital file count |
| Datenvolumen_MB | `stabs-ext:Datenvolumen_MB` | Data volume (MB) | - | Digital storage size |
| Dauer | `stabs-ext:Dauer` | Duration | `quantity:Time` | Playback time |
| Umfang_approximativ | `stabs-ext:Umfang_approximativ` | Approximate extent | - | Estimated extent |

**Property**: `rico:hasExtentType`

---

## Carrier Types (stabs-crt)

**Namespace**: `https://ld.bs.ch/RiC/vocabularies/carrierTypes/`

Film carrier materials:
- `stabs-crt:13029` - Cellulose nitrate
- `stabs-crt:13030` - Cellulose acetate
- `stabs-crt:13031` - Polyester
- `stabs-crt:13042` - Acetate
- `stabs-crt:13043` - Nitrate

**Property**: `rico:hasCarrierType`

---

## Film Types (stabs-fit)

**Namespace**: `https://ld.bs.ch/RiC/vocabularies/filmTypes/`

Film element types (25+ terms):
- `stabs-fit:13018` - Vorfuehrkopie (Release print)
- `stabs-fit:13019` - Umkehroriginal (Reversal original)
- `stabs-fit:13020` - A/B-Rollen (A/B rolls)
- `stabs-fit:13044` - Positiv
- `stabs-fit:13045` - Umkehrpositiv
- `stabs-fit:13046` - Negativ
- `stabs-fit:13047` - Umkehrnegativ
- ...and more

**Property**: `stabs-rico:hasFilmType`

---

## Identifier Types (stabs-idt)

**Namespace**: `https://ld.bs.ch/RiC/vocabularies/identifierTypes/`

| Term | URI | Label | Description |
|------|-----|-------|-------------|
| Alte_Signatur | `stabs-idt:Alte_Signatur` | Old Signature | Previous signature from another system |
| Fruehere_Signatur | `stabs-idt:Fruehere_Signatur` | Previous Signature | Previous signature |
| Fruehere_StABS_Signatur | `stabs-idt:Fruehere_StABS_Signatur` | Previous StABS Signature | Previous signature within StABS |

**Property**: `rico:hasIdentifierType`

---

## Access Rules (stabs-acr)

**Namespace**: `https://ld.bs.ch/RiC/vocabularies/acRules/`

| Term | URI | Label | Definition |
|------|-----|-------|------------|
| freeonline | `stabs-acr:freeonline` | Free online | Freely available online |
| orderablerr | `stabs-acr:orderablerr` | Orderable (reading room) | Orderable for reading room access |
| orderablerp | `stabs-acr:orderablerp` | Orderable (reproduction) | Orderable for reproduction |
| protected | `stabs-acr:protected` | Protected | Protected access |

**Property**: `rico:isAssociatedWithRule`

---

## Copyright Status (stabs-crs)

**Namespace**: `https://ld.bs.ch/RiC/vocabularies/crStatus/`

| Term | URI | Label | Definition |
|------|-----|-------|------------|
| pd | `stabs-crs:pd` | Public Domain | No copyright restrictions |
| sa | `stabs-crs:sa` | State Archives | Owned by StABS |
| un | `stabs-crs:un` | Unknown | Status unclear |
| cr | `stabs-crs:cr` | Creator | Creator holds rights |
| or | `stabs-crs:or` | Orphaned | No identifiable rights holder |

**Property**: `rico:isAssociatedWithRule`

---

## Representation Types (stabs-rpt)

**Namespace**: `https://ld.bs.ch/RiC/vocabularies/representationTypes/`

| Term | URI | Label | Description |
|------|-----|-------|-------------|
| IiifType | `stabs-rpt:IiifType` | IIIF Type | IIIF Presentation Manifest |
| FcType | `stabs-rpt:FcType` | File Collection Type | File collection |

**Property**: `rico:hasRepresentationType`

---

## Thesaurus Types (stabs-tht)

**Namespace**: `https://ld.bs.ch/RiC/vocabularies/thesaurusTypes/`

| Term | URI | Label | Description |
|------|-----|-------|-------------|
| Personenbegriffe | `stabs-tht:Personenbegriffe` | Person Concepts | Thesaurus for person names |
| Ortsbegriffe | `stabs-tht:Ortsbegriffe` | Place Concepts | Thesaurus for place names |

**Property**: `skos:inScheme`

---

*See [Data-Model-Overview](Data-Model-Overview) for the big picture*
*See [Class-Documentation](Class-Documentation) for class details*
