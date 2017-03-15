The demo chunk is `DEMO_chunk_LA112.U.R`. Steps to translate it into new data system:

## 1. Open an issue

## 2. Update (sync) your `gcamdata` repository

This ensures that you're up-to-date with any changes.

## 2. Open both the RStudio project files for both the new and old data systems

## 3. Find the chunk in the new data system

## 4. Find and run the chunk in the old data system

## 5. Enable and run the chunk in the new system

## 6. Deal with initial error: files not found

## 7. Translate first part of code

```R
L112.RsrcCurves_Mt_R_U <- tibble(GCAM_region_ID = 1,
                                 resource = A12.U_curves$resource,
                                 subresource = A12.U_curves$subresource,
                                 grade = A12.U_curves$grade,
                                 extractioncost = A12.U_curves$extractioncost,
                                 available = A12.U_curves$available)
```

At this point, tie this into the output.

Run the chunk!

## 7. Translate second part of code

- debugging: driver() -> x, browser()

Constant
```R
L112.RsrcCurves_Mt_R_U$DEMO_VALUE <- energy.DEMO_CONSTANT
```

## 8. Translate third part of code

- simple base -> tidyr/dplyr example
	reshape, a match, an aggregate

## 9. Find a mistake and fix it

## 10. Test


- commit

- push
