# Erklärung der Konzepte

# Schema der URI

```
https://ld.bs.ch/ais/File/{0}
https://ld.bs.ch/ais/File/{0}/Location
```

[Abfragebeispiel]() 

# Klassen

Klasse | Verwendung | Quelle
--- | --- | ---
`premis:File` | Klasse für einzelne Dateien (ev. auch IIIF-Manifeste) | -
`premis:StorageLocation` | Klasse für Speicherort von Dateien | -

# Eigenschaften

property | Datentyp | Inhalt | Quelle 
--- | --- | --- | --- 
`premis:storedAt` | URI | Verweis auf die Instanz der jeweiligen `premis:StorageLocation` | -
`relSubType:isp` | URI | "A relationship in which the object is contained in the related object when these are the same object category." | -
`rdfs:seeAlso` | URI | Link auf den Web-Viewer für digitale Objekte | -
`premis:medium` | URI | `contentLocationType.URI`. Angabe der Art der Speicherung | -
`rdf:value` | URI | Pfad zum Objekt im S3-Speicher | -
