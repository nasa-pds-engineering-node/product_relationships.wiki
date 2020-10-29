# Simple Types from XML Schema

## Numbers
```
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>

<urn:nasa:pds:context:target:dwarf_planet.136199_eris>
  <pds:name> "Eris";
  <pds:semi_major_axis_au> "67.6681"^^xsd:float;
  <pds:year_discovered> "2003"^^xsd:integer.
```

## Dates
Data:
```
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
PREFIX pds: <pds:>

<urn:nasa:pds:context:investigation:mission.2001_mars_odyssey>
  pds:start_date "2001-01-04"^^xsd:date;
  pds:stop_date "3000-01-01"^^xsd:date.
```

Query:
```
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>

SELECT *
WHERE {
  ?id rdf:type <pds:Mission>.
  ?id <pds:start_date> ?start_date
  FILTER ( ?start_date > "2000-01-01"^^xsd:date)
}
```


