# Common Fails and How to Fix Them

## Failure: matches old data system output (@test_oldnew.R#XX) ----------------- length(oldf) == 1 isn't true. Either zero, or multiple, comparison datasets found for XXXX.csv
Check to make sure you added the file from the old data system into the comparison data file.

## Unable to Debug after failing tests
Check that the @export tag is in the file header. If not, add then Document, Build and Reload, etc...
