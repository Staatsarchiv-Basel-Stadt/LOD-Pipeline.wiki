### Schema der URI

```
https://ld.bs.ch/Event/[id]
```

[Abfragebeispiel](https://s.zazuko.com/4N8eLs)

# Klassen

Klasse | Verwendung | Quelle
--- | --- | ---
`rico:Activity` | als Klasse für alle im Datenset dokumentierten archivischen Ablieferungen verwendet | Modul "Ablieferungen" des Archivsystems

# Eigenschaften

property | Datentyp | Inhalt | Quelle 
--- | --- | --- | --- 
`rico:name ` | string | Ablieferungsnummer bestehend aus Jahr und Laufnummer | DE:JAHR_LAUF_NR
`rico:identifier` | string | Identifier der Ablieferung | DE:ID_NR
`rico:type` | string | Typologisierung der Ablieferungen gemäss interner Regeln | DE:TYP, DE:SUBTYP
`rico:hasActivityType ` | URI | Gemäss lokalen Aktivitätstypen, immer `stabs-act:Ablieferung` | -
`rico:agentOrActivityIsTargetOfProvenanceRelation` | string | Name der aktenbildenden Stelle | DE:AKTENBILDENDE_STELLE
`rico:date` | string | Laufzeit der abgelieferten Akten | DE:ZEITRAUM_PERIODE
