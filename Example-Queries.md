## Find the collection for a particular product using the product LIDVID
#### Query
```
select *
where {
  ?colid <pds:lidvid_ref> <urn:nasa:pds:kaguya_grs_spectra:data_spectra:kgrs_calibrated_spectra_per2::1.0>.
  ?colid <pds:title> ?title.
}
```
#### Results
```
<urn:nasa:pds:kaguya_grs_spectra:data_spectra::1.0>  "Kaguya Gamma-Ray Spectrometer Corrected Spectra Collection"
```

## Find the bundle for a particular product using the product LIDVID

## Find the products that belong to a collection using the collection LIDVID

## Find the products that belong to a bundle using the bundle LIDVID
    
## Find the collections that belong to a bundle from the bundle LIDVID

## Find the bundle for a specific collection from the collection LIDVID

## Find the products referenced by a product from the product LIDVID

## Find the context products referenced by a product (incl bundle and collection) from LIDVID

