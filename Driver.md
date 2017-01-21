The driver runs the GCAM data system.

Located in `R/driver.R`, it:

* Scans the package to find all available [[Chunks]].
* Queries the chunks for their inputs requirements and outputs.
* Runs the chunks one by one, feeding data from one to another.
* Does extensive [[error checking|What Chunks Get Tested On]].

Normally, you should never have to deal with the driver, except by invoking it:
```R
# run the driver, building all inputs
driver()

# run it quietly, saving all outputs
x <- driver(quiet = TRUE)
```