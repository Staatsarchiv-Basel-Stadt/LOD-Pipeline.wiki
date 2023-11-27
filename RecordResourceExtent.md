### Schema der URI

```
https://ld.bs.ch/Record/[id]/Extent/[type-string]

[type-string] = linear-meters / number-of-units / number-of-files / volume-of-data / extent-approximative
```

[Abfragebeispiel](https://s.zazuko.com/aS2YAC) (zeigt nicht alle dokumentierten Klassen und Eigenschaften)

# Klassen

Klasse | Verwendung | Quelle
--- | --- | ---
`rico:RecordResourceExtent`  | für sämtliche Umfangsangaben von `rico:RecordResource`-Instanzen | Sämtliche Verzeichnungseinheiten aus scopeArchiv

# Eigenschaften

property | Datentyp | Inhalt | Quelle 
--- | --- | --- | --- 
`rico:isExtentOf` | URI | Verweis auf Record, dessen Umfang angegeben wird | DE:ID_NR
`rico:hasExtentType` | URI | Gibt den Typ der Umfangsangabe an, gemäss [spezifischem Vokabular `stabs-ext`](https://ld.bs.ch/vocabularies/vocabularies/extentTypes) | ISAD(G): 
`rico:quantity` | string (`xsd:decimal` oder `xsd:integer`) | Anzahl Laufmeter oder Datenvolumen (MB) | DE:LAUFMETER, DE:DATENVOLUMEN_MB, DE:ANZAHL_DATEIEN / ISAD(G):
`rico:descriptiveNote` | string | Beschreibung der Instanz (Typ) | -
`rico:hasUnitOfMeasurement` | URI | Masseinheit | immer `http://qudt.org/vocab/unit/M`
`rico:rico:textualValue` | string | Geschätzter Umfang in Textform | DE:UMFANG_GESCHAETZT
