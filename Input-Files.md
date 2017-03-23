Most (all?) input files are comma separated value (CSV).


Compress any file larger than ~1 MB (giving it either a `.zip` or `.gz` extension).

- look at (open) files as they're brought over from old data system
- check how/if documented
- open an issue if documentation not adequate
- Be careful with editing in Excel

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

Common units and how they should be abbreviated:

Unit or situation | Example 'Units' entry
----------------- | -----------------------
No units          | Unitless
Various units     | Mt for 'x', USD1990 for 'y'

