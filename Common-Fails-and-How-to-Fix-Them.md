# Failed -------------------

### Failure: matches old data system output (@test_oldnew.R#XX) ----------------- length(oldf) == 1 isn't true. Either zero, or multiple, comparison datasets found for XXXX.csv
Check to make sure you added the file from the old data system into the comparison data folder (`tests/testthat/comparison_data/`).

### Unable to Debug after failing tests
Check that the `@export` tag is in the file header. If not, add then Document, Build and Reload, etc. Or, prefix your chunk name with `gcamdata:::`, e.g. `debug(gcamdata:::my_chunk_name)`.

### FLAG_LONG_YEAR_FORM specified in XXX but no 'year' and 'value' columns present
If you add `FLAG_LONG_YEAR_FORM` the test code attempts to reshape your data to a 'wide' format, with years in individual columns. To do so there need to be columns named `year` and `value`.