Most input files are comma separated value (CSV).

The [[Driver]] will throw an error if the input files needed by your chunk aren't available. These need to be copied over from the old data system; we also require some QA/QC to be done on them as well.

- look at (open) files as they're brought over from old data system
- check how/if documented
- If documentation isn't adequate, fix if possible
- If documentation isn't adequate and you can't fix, open an issue!
- **We require CSV files to have metadata headers**. See below.
- Be careful with editing in Excel (e.g., a comma within a line will result in a tab and the remainder of the line will not be read in by the metadata parser)

Please compress any file larger than ~1 MB (giving it either a `.zip` or `.gz` extension).

## Documenting input files

All CSV input files should have a header that looks something like this:

```
# File: filename [REQUIRED]
# Title: Title of dataset [REQUIRED]
# Units: Units [REQUIRED]
# Comments: Comments, may be multiline
# Description: A synonym for comments, may be multiline
# Source: Citation or source if available
(data starts here)
```

You may use "Unit" or "Units"; "Comments" or "Description"; and "Reference", "References", "Source", or "Sources".

### Units

If the data in this source file all have one unit, that unit should be provided as noted above. Some other situations that may be encountered are noted below and how they should be abbreviated:

Unit or situation | Example 'Units' entry
----------------- | -----------------------
No units          | NA or None
Unitless          | Unitless
Variables with more than one unit in the same table  | Mt for 'x', USD1990 for 'y'
Units given as a column (or perhaps row) in the csv table     | Units-in-table

**Do not guess at units!** Find the original source file or ask someone if you are not certain. As a last resort, "unknown" is acceptable (but in that case be sure to open an issue).