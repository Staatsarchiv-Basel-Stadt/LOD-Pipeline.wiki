Hier werden beispielhafte SPARQL-Abfragen dokumentiert (erst provisorische Notizen).

**nicht anwendbar (04.01.2024)**

## Ablieferungen

CONSTRUCT-Query, gibt Ablieferungen und damit verbundene Records aus

```sparql
PREFIX rico: <https://www.ica.org/standards/RiC/ontology#>

CONSTRUCT {
  ?s rico:name ?name ;
     rico:type ?type ;
     rico:resultsOrResultedIn ?p .
  ?p rico:identifier ?sig .
  }
WHERE {GRAPH <https://ld.bs.ch/graph/ais-metadata> {
    ?s a rico:Activity ;
       rico:name ?name ;
       rico:type ?type ;
       ^rico:resultsOrResultedFrom ?p . 
    ?p rico:identifier ?sig .

}
}
```