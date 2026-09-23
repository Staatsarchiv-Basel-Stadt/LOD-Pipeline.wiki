# Schema der URI

```
https://ld.bs.ch/ais/Record/[id]/BibliographicResource
```

[Abfragebeispiel (folgt)]

# Klassen

Klasse | Verwendung | Quelle
--- | --- | ---
`dcterms:BibliographicResource`  | für sämtliche bibliografischen Angaben zu Verzeichnungseinheiten | Datenelemente "Veröffentlichungen" und "Literatur zum Bestand insgesamt"
`rico:RecordSet` | für sämtliche bibliografischen Angaben zu Verzeichnungseinheiten | Datenelemente "Veröffentlichungen" und "Literatur zum Bestand insgesamt"
`rico:RecordResource` | explizit vergeben | -

# Eigenschaften

property | Datentyp | Inhalt | Quelle 
--- | --- | --- | --- 
`dcterms:bibliographicCitation` | Literal | enthält bibliografische Angaben | DE:VEROEFFENTLICHUNGEN, DE:LITERATUR_BEST_INSG
`dcterms:subject` | URI | Verweis auf [Record oder RecordSet](Record), der Thema der bibliografischen Ressource ist | DE:ID_NR
`rico:hasOrHadSubject` | URI | Verweis auf [Record oder RecordSet](Record), der Thema der bibliografischen Ressource ist | DE:ID_NR
`rico:hasRecordSetType` | URI | Verweis auf lokal verwendete Record Set-Typen (`stabs-rst`), spezifischer Typ [`stabs-rst:BibRes`](https://ld.bs.ch/RiC/vocabularies/recordSetTypes/BibRes) | -
`rico:name` | Literal | enthält Standardtext: `Bibliografische Ressourcen zu [Signatur]` | DE:SIGNATUR
`rico:scopeAndContent` | Literal | enthält bibliografische Angaben | DE:VEROEFFENTLICHUNGEN, DE:LITERATUR_BEST_INSG

# Bemerkungen

Der Literal enthält sämtliche bibliografische Angaben einer Verzeichnungseinheit, inkl. Zeilenumbrüche und Überschriften. Publikationen sind nicht getrennt aufgeführt.