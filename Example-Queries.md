## Missions to Asteroids
Reference type **"investigation_to_target"** doesn't provide enough granularity to run similar query in Elasticsearch.

### Query
```
select 
  ?mtitle ?atitle
where {
  ?mid <pds:type> "mission".
  ?mid <pds:title> ?mtitle.
  ?mid <pds:lid_ref> ?lidref.
  ?aid <pds:lid> ?lidref.
  ?aid <pds:type> "asteroid".
  ?aid <pds:title> ?atitle.
}
```
### Results
|Mission|Asteroid|
|---|---|
|"CASSINI-HUYGENS"|"2685 Masursky"|
|"DAWN MISSION TO VESTA AND CERES"|"4 Vesta"|
|"GALILEO"|"243 Ida"|
|"GALILEO"|"951 Gaspra"|
|"HAYABUSA"|"25143 Itokawa"|
|"INTERNATIONAL ROSETTA MISSION"|"21 Lutetia"|
|"INTERNATIONAL ROSETTA MISSION"|"2867 Steins"|
|"NEAR EARTH ASTEROID RENDEZVOUS"|"253 Mathilde"|
|"NEAR EARTH ASTEROID RENDEZVOUS"|"433 Eros"|
|"Origins, Spectral Interpreation, Resource Identification, Security, Regolith Explorer (OSIRIS-REx) Mission"|"101955 Bennu"|
|"STARDUST"|"5535 Annefrank"|
