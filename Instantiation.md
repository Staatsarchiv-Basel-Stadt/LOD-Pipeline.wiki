### Schema der URI

```
https://ld.bs.ch/Instantiation/[id]-i1
```

[Abfragebeispiel](https://s.zazuko.com/95NoAi) 

# Klassen

Klasse | Verwendung | Quelle
--- | --- | ---
`rico:Instantiation` | Klasse sämtlicher Instantiationen | Sämtliche Verzeichnungseinheiten ohne Kinder (Blätter) aus scopeArchiv erhalten eine Instanz von `rico:Instantiation`

# Eigenschaften

property | Datentyp | Inhalt | Quelle 
--- | --- | --- | --- 
`rico:hasCarrierType` | URI | noch undefiniert, kann mit ["RDA Carrier Types"](https://www.rdaregistry.info/termList/RDACarrierType/) spezifiziert werden  | -
`rico:hasRepresentationType` | URI | noch undefiniert, kann mit ["RDA Media Types"](https://www.rdaregistry.info/termList/RDAMediaType/) spezifiziert werden | -
`rico:identifier` | string | Signatur | DE:SIGNATUR / ISAD(G): 3.1.1
`rico:isInstantiationOf` | URI | Bezug zu entsprechenden `rico:RecordResource` | -
`rico:physicalCharacteristics` | string | Beschreibung von bemerkenswerten Eigenschaften (Träger, Technik) | DE:PHYSISCHE_BESCHAFFENHEIT / ISAD(G): 3.4.3
`rico:title` | string | Titel | DE:TITEL / ISAD(G): 3.1.2
