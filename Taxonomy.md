## General
For specimens identified to the genus but without a specific epithet, use “sp.” a la “Canus sp.” Do not use "sp." for identifications above the genera. For example, "Mammalia" not "Mammalia sp."

When adding new taxonomy to Arctos, include an appropriate reference, e.g. Clement's World Checklist for birds.

CHAS collections frequently include numerous very old taxonomic names, many of which do not exist any more and possibly only existed very briefly. These names were mapped to current taxonomy whenever possible but also retained as unaccepted determinations because many of the specimens are only labeled with their old taxonomy.

## Discipline specific information

### Entomology collection (CHAS:Ento)
Less systematic quality control has been done for the Entomology collection's taxonomy and identifications. The only immediately apparent issue is [A {string} identifications](http://handbook.arctosdb.org/documentation/identification.html#a-string-formula) linked to family-level taxonomy, because label data used abbreviated genus names and the correct genus has not yet been determined (e.g. [CHAS:Ento:10568.2](https://arctos.database.museum/guid/CHAS:Ento:10568.2)).

There are also certain specimens with non-insect higher taxonomy (e.g. [CHAS:Ento:14469](https://arctos.database.museum/guid/CHAS:Ento:14469)) that are therefore not translated as insects to the data aggregators, but this is not systematic and might be due to homonym taxa in other clades. This will be resolved once Arctos supports [multiple classifications](https://github.com/ArctosDB/arctos/issues/1852) per taxon name.

### Herpetology (CHAS:Herp)
In 2009, collection inventory volunteer and herpetologist, Tom Anton, updated identifications during his inventory of specimens, but did not record verbatim identifications. Collection volunteer, John Archer, has since reinventoried and has recorded identifications verbatim based on what is written on specimen labels. When this collection is migrated to Arctos, we must ensure that we distinguish between Tom Anton's updates and the original identifications. Using catalogue book records (not yet digitized) as a basis of comparison will be vital to this process.

### Malacology collection (CHAS:Inv)
During Arctos migration, Malacology identification updates were largely automated using the World Register of Marine Species' (WoRMS) data set. According to Phyllis Sharp, Marine Invertebrates Collection Associate at the Denver Museum of Nature and Science, this is a highly reputable source that is widely used in the shell world. This said, the WoRMS data set is largely comprised of marine species (surprise!). Terrestrial and freshwater mollusk species are currently being added, but their records are less complete. Because of this, many terrestrial and freshwater species names in CHAS:Inv are still out of date and are slowly being researched and updated manually. We are using the following resources:
* World Register of Marine Species, http://www.marinespecies.org/
* Carnegie Museum of Natural History Land Snails and Slugs of the Mid-Atlantic and Northeastern United States, https://www.carnegiemnh.org/science/mollusks/
* Freshwater Gastropods of North America, http://www.fwgna.org/species/
* Mussel Project, http://mussel-project.uwsp.edu/
* Malacolog (last updated in 2009), http://www.malacolog.org/
* Worldwide Mollusc Species Data Base (used as a last resort), http://www.bagniliggia.it/WMSD/Lindex_aaa.htm

### Mammalogy collection (CHAS:Mamm)
Most mammal specimens currently only have a species-level identifications, even though subspecific epithets were designated when the specimens were originally collected/identified. Based on data captured during the inventory and old database files, excluding subspecies was likely a curatorial decision made during the late 1980s and early 1990s when the collection was originally digitized using FileMaker Pro. It is unknown whether this was done in consultation with a mammalogist, or whether this was an arbitrary decision to suit the database's original structure. No matter the reason behind originally generalizing specimen identification data, all original trinomial names should be captured in either a currently "accepted" identification (which came directly from the FileMaker records), or in an "unaccepted" identification (transcribed from label data during the 2008-2012 inventory) to preserve all assertions of specimen identification.

This said, some subspecific epithets that were not captured during the Arctos migration. The reason for this is unclear, as no pattern to these omissions is immediately apparent. In 2019, we loaded more sub-species level identifications based off of inventory data and FileMaker exports, however there may still be omissions. This should be a target for future quality control measures that compare Arctos identifications to inventory spreadsheet data to ensure that all identifications are captured in Arctos.

### Oology collection (CHAS:Egg)
The oology collection's event data appear to have been loaded in stages to capture raw label/inventory data and georeferences that we assigned by an intern in July 2016. This stepwise migration created two specimen events for certain egg specimens and, subsequently, eggs with two events appeared twice in data aggregator datasets (e.g. GBIF, iDigBio). To rectify this, an intern verified event data on Arctos using archived egg cards in Oct 2019 - May 2020, unaccepting invalid or duplicate spatial data and updating database records with any missing collecting data from the egg cards. Her workflow can be found here. After she rectified all duplicate specimen events, she went on to verify, update, and add georeferencing for the remainder of the egg collection. However, her project was interrupted by the COVID-19 pandemic museum shutdown and should be resumed by future interns.

The CHAS:Bird and Mamm datasets experienced similar event duplication and/or spatial data migration issues related to georeferencing, but these issues were much more easily rectified using programmatic tools because the event duplication for these collections was more systematic with fewer inexplicable exceptions and patterns. These two datasets would benefit from further ground truthing against label data, but for now, the overall data health for Bird and Mamm appears to be good.