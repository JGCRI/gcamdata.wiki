Most (all?) input files are comma separated value (CSV).


Compress any file larger than ~1 MB (giving it either a `.zip` or `.gz` extension).

- look at (open) files as they're brought over from old data system
- check how/if documented
- open an issue if documentation not adequate
- Be careful with editing in Excel (e.g., a comma within a line will result in a tab and the remainder of the line will not be read in by the metadata parser)

## Documenting input files

All CSV input files should have a header that looks like this:

```
# File: filename
# Title: Title of dataset [REQUIRED]
# Units: Units [REQUIRED]
# Comments: Comments, may be multiline
# Description: A synonym for comments, may be multiline
# Source: Citation or source if available
(data starts here)
```

### Units

If the data in this source file all have one unit, that unit should be provided as noted above. Some other situations that may be encountered are noted below and how they should be abbreviated:

Unit or situation | Example 'Units' entry
----------------- | -----------------------
No units          | Unitless
Variables with more than one unit in the same table  | Mt for 'x', USD1990 for 'y'
Units given as a column (or perhaps row) in the csv table     | Units-in-table

Do not guess at units! Find the original source file or ask someone if you are not certain. For the DSR in the near-term, "unknown" could be acceptable until someone who knows for sure can fill this in.