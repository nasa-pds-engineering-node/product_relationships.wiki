# Simple Types from XML Schema

```
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>

<urn:nasa:pds:context:target:planet.earth>
  <pds:name> "Earth";
  <pds:diameter_km> "12756"^^xsd:float.
```

## Dates
```
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
PREFIX pds: <pds:>

<urn:nasa:pds:context:investigation:mission.2001_mars_odyssey>
  pds:start_date "2001-01-04"^^xsd:date;
  pds:stop_date "3000-01-01"^^xsd:date.
```


