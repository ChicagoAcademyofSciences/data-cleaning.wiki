The following can be problematic in your .csv file when you are trying to use the Arctos bulkloader:

* Return carriages. Search for and replace return carriages in Excel using ‘Ctrl+J’ (find box will look empty except for a tiny dot). Alternatively, use the tool in the Arctos bulkloader to "strip trailing spaces, etc."
* Special characters. Encode text in UTF-8 as a standard.
* Final blank row added to the end of a .csv file. Both Excel and OpenRefine often add a final blank row when data is saved as a .csv file. Arctos will load this as a blank row which you can then delete from the bulkloader, or you can open the .csv in a text editor (e.g. Notepad) and delete it there.