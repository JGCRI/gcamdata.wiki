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
# Column types: iiccnn
(data starts here)
```

You may use "Unit" or "Units"; "Comments" or "Description"; and "Reference", "References", "Source", or "Sources".

**January 2019 note**: the "Column types" header line above is now mandatory, and gives the type (technically, the R _class_) that should be assigned to each column. The most common types are "i"=integer, "n"=numeric, "c"=character (string), and "l"=logical. A full list of supported types can be found [here](https://readr.tidyverse.org/reference/read_delim.html).  Note that an "admin" (i.e. not exported) function called `add_column_types_header_line` is provided which will guess column types and update CSV files that did not include this metadata (by default: `overwrite = FALSE`) for you.

### Units

If the data in this source file all have one unit, that unit should be provided as noted above. Some other situations that may be encountered are noted below and how they should be abbreviated:

Unit or situation | Example 'Units' entry
----------------- | -----------------------
No units          | NA or None
Unitless          | Unitless
Variables with more than one unit in the same table  | Mt for 'x', USD1990 for 'y'
Units given as a column (or perhaps row) in the csv table     | Units-in-table

**Do not guess at units!** Find the original source file or ask someone if you are not certain. As a last resort, "unknown" is acceptable (but in that case be sure to open an issue).