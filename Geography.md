
[Arctos-Lookup-Master-Geography](https://github.com/ChicagoAcademyofSciences/data-cleaning)

To batch process geography data from raw CHAS spreadsheets, trim whitespace and concatenate: continent,country,stateProvince,county,municipality. Use the geography lookup file to match to Arctos identities.

Make sure that the most specific locality information is copied into the SPEC_LOC field, as this is what is used for georeferencing.