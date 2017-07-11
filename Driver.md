The driver runs the GCAM data system.

Located in `R/driver.R`, it:

* Scans the package to find all available [[Chunks]].
* Queries the chunks for their inputs requirements and outputs.
* Runs the chunks one by one, feeding data from one to another.
* Does extensive [[error checking|Chunk Testing]].

Normally, you should never have to deal with the driver, except by invoking it:
```R
# run the driver, building all inputs
driver()

# run it quietly, saving the input for a chunk you're working on
x <- driver(quiet = TRUE, stop_before = "my_chunk_name")
```
