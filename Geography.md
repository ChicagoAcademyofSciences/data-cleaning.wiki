## Using the Arctos geography lookup

Use the file [Arctos-Lookup-Master-Geography](https://github.com/ChicagoAcademyofSciences/data-cleaning/tree/master/lookups) to process raw spreadsheet data and check for errors in OpenRefine. Prepare raw spreadsheet data for the lookup by trimming whitespace and concatenating like so: *continent,country,stateProvince,county,municipality*.

## Adding higher geography to Arctos

If you need to add a value for [HIGHER_GEOG](http://handbook.arctosdb.org/documentation/higher-geography.html) to Arctos, do so by cloning a similar value and editing to reflect your needs. Always include a reference, either from Wikipedia or Getty Thesaurus of Geographic Names. Adding a new island group or feature requires action from Dusty.

## Making sure that geography data is maximized for georeferencing

Georeferencing in Arctos is by locality, which is determined by unique combinations of HIGHER_GEOG and SPEC_LOCALITY. Verbatim locality information exists on the specimen event level, and is not connected to an Arctos locality. Therefore, it is important to make sure that any information relevant to georeferencing is included in the SPEC_LOCALITY field. For example, if the verbatim locality is "50 yards west of the left bank of the Des Plains River. Muddy." then the SPEC_LOCALITY should be something like "50 yards west of left bank of Des Plains River."

Cluster SPEC_LOCALITY values as much as you can without losing information. Consider the scale of georeferencing when doing so. Each SPEC_LOCALITY must be georeferenced individually, and will include a margin of error, so there may be times when it makes sense to combine otherwise unique SPEC_LOCALITY values. That said, using standard protocols, like MaNIS Georeferencing Guidelines, specimens collected at localities as similar as "near the intersection of N Ravenswood Ave and Irving Park Road" and "intersection of N Ravenswood Ave and Irving Park Road" will be geoereferenced differently and should therefore maintain different SPEC_LOCALITY values. Use your judgement and _always_ maintain verbatim locality values as they are written.