# DSR training part 2

## An introduction to the `gcamdata` repository

(Show them around)

## Translating a code chunk

The demo chunk is `DEMO_chunk_LA112.U.R`. Steps to translate it into new data system:

### 1. Open an issue

This may be done for you when we go 'live', but for now, [open an issue](https://github.com/JGCRI/gcamdata/issues) titled "DEMO_chunk_LA112.U.R" and assign it to yourself.

### 2. Update (sync) your `gcamdata` repository

This ensures that you're up-to-date with any changes. Ensure that the `gcamdata` package build, loads, and tests without any problem.

If you're comfortable with Git, you may want to create a new branch at this point.

### 3. Open the RStudio project files for both the new and old data systems

Open them in two _concurrent_ sessions.

### 4. Find the chunk in the new data system

Search, or look through the list of pre-generated chunks.

### 5. Find and run the chunk in the old data system

Search, or use the filename to locate the correct folder. Our demo chunk is located in `energy-processing-code/level1/L112.U_DEMO.R`. Open it.

To run the chunk follow these steps:
* Change the Files pane to `energy-processing-code/` (i.e., go up one level)
* Set the working directory to this (Session -> Set Working Directory -> To Files Pane Location)
* Type `ENERGYPROC_DIR <- getwd()` on the command line
* Source the code

### 6. Enable and run the chunk in the new system

* Remove `_DISABLED` in two spots (function name and documentation)
* Build and re-load
* `driver()`

### 7. Deal with initial error: files not found

So our new chunk immediately throws an error:
>Couldn't find required data common/GCAM_region_names

Notice that the new chunk declares as one of its inputs `FILE = "common/GCAM_region_names"`, and this
file must not exist yet in the new data system. To fix:
* Go find the file in the old system. The "common/" above gives you a clue where it is (`_common/mappings/`)
* Copy it into the new system, into `inst/extdata/common/`

(More information can be found on the Wiki Page [[Chunk Inputs and Globals]].)

Build and re-load, and run again. You'll hit another file-not-found error, which you can fix similarly.

Once the chunk has all its file inputs, it will run but then hit another error:
> Precursors 'precursor1precursor2etc' for 'L112.RsrcCurves_Mt_R_U_DEMO' aren't inputs - chunk module_energy_LA112.U 

This is occurring because **every chunk output must have defined precursors from one or more of the chunk inputs**, and we haven't set any yet (the code skeleton we're working from doesn't fill in those names). Go up a few lines and for now change the relevant line to:
```R
      add_precursors("L113.RsrcCurves_EJ_R_MSW") %>%
```

Hurray! It runs! ...but the tests (Build -> Test Package) fail. Why?

### 8. Translate first part of code

The first part of the code is trivial to translate; just remember that we're using `tibble` instead of `data.frame` throughout the new data system:
```R
L112.RsrcCurves_Mt_R_U <- tibble(GCAM_region_ID = 1,
                                 resource = A12.U_curves$resource,
                                 subresource = A12.U_curves$subresource,
                                 grade = A12.U_curves$grade,
                                 extractioncost = A12.U_curves$extractioncost,
                                 available = A12.U_curves$available)
```

At this point, tie this into the output (replace `tibble() %>%` with `L112.RsrcCurves_Mt_R_U %>%`).

Run the chunk! We now have actual data flowing out. We can check this:
```R
driver() -> x
x[["L112.RsrcCurves_Mt_R_U_DEMO"]]
attributes(x[["L112.RsrcCurves_Mt_R_U_DEMO"]])  # look 'behind the scenes'
```

### 9. Translate second part of code

The next part of the code uses a constant defined somewhere else in the (old) data system:
```R
L112.RsrcCurves_Mt_R_U$DEMO_VALUE <- ENERGY_DEMO_CONSTANT
```

We need to go find where it's defined (Edit -> Find in Files) and then put it into the new data system, in `R/constants.R`. At the bottom of that file, add our new constant:

```R
# ======================================================================
# Energy (demo) constants

energy.DEMO_CONSTANT <- 1
```

...and now translate the new line into our chunk, using a dplyr-style pipeline (see [[Coding Guidelines and Style]]):

```R
tibble(GCAM_region_ID = 1,
       resource = A12.U_curves$resource,
       subresource = A12.U_curves$subresource,
       grade = A12.U_curves$grade,
       extractioncost = A12.U_curves$extractioncost,
       available = A12.U_curves$available) %>%
  mutate(DEMO_VALUE = energy.DEMO_CONSTANT) ->
  L112.RsrcCurves_Mt_R_U
```

### 10. Debugging

At this point, we might not want to re-build and reload all the time, but be able to iteratively run or debug our chunk without waiting around for the rest of the data system:
```R
driver() -> x
module_energy_LA112.U_DEMO("MAKE", x)
debug(module_energy_LA112.U_DEMO)
module_energy_LA112.U_DEMO("MAKE", x)
```

It's also easy to highlight sections in the old code and run them one at a time, then print out data structures etc.

### 11. Find a pre-existing mistake and fix it

There's one other line of "computational" code we need to translate, but as we're doing this, we realize that this is really the wrong way to do this. The problem is that **we can't make an immediate fix**, because the testing code's job is to verify that we're producing _exactly_ the same outputs as the old system. In this case, code in a fix like this:

```R
if(OLD_DATA_SYSTEM_BEHAVIOR) {
  # put the incorrect translated code, that produces identical output, here
} else {
  # put your fixed code, that produces new output, here
}
```

In this specific case, it will look like:

```R
if(OLD_DATA_SYSTEM_BEHAVIOR) {
  L112.RsrcCurves_Mt_R_U$DEMO_OOPS <- 1
} else {
  L112.RsrcCurves_Mt_R_U$DEMO_OOPS <- 2  # fixed from old data system
}
```

### 12. A data merge -> join

Finally, there's a `merge` call in the old code. We translate this to a `left_join` and have our final data pipeline:

```R
tibble(GCAM_region_ID = 1,
       resource = A12.U_curves$resource,
       subresource = A12.U_curves$subresource,
       grade = A12.U_curves$grade,
       extractioncost = A12.U_curves$extractioncost,
       available = A12.U_curves$available) %>%
  mutate(DEMO_VALUE = energy.DEMO_CONSTANT) ->
  L112.RsrcCurves_Mt_R_U

if(OLD_DATA_SYSTEM_BEHAVIOR) {
  L112.RsrcCurves_Mt_R_U$DEMO_OOPS <- 1
} else {
  L112.RsrcCurves_Mt_R_U$DEMO_OOPS <- 2  # fixed from old data system
}

RsrcCurves_Mt_R_U %>%
  left_join(GCAM_region_names, by = "GCAM_region_ID") %>%
  ...
```

Build, re-load, run the driver, and invoke tests...why are we still failing?!?

### 13. Flags, units, description

We're failing because of the shape of the data. For most data system chunks, we're going to 
transform the datasets to 'long' form and leave them that way. But this means we need to signal
the testing code that this dataset has a different form than the original, and the code skeleton has this 
signal pre-written into it:

```R
      # typical flags, but there are others--see `constants.R`
      add_flags(FLAG_LONG_FORM, FLAG_NO_XYEAR) ->
```

Whoops! For THIS dataset, we haven't reshaped it, so it's the same form as the original. So we need to remove that `FLAG_LONG_FORM` flag.

While we're at it, let's fill in appropriate descriptions and units for this output, and **update the precursors** to correctly reflect the processing.

```R
      add_precursors("L113.RsrcCurves_EJ_R_MSW", "GCAM_region_names") %>%  # because both went into output data
      add_flags(FLAG_NO_XYEAR) ->
      L112.RsrcCurves_Mt_R_U_DEMO
```

Build, reload, run the driver, run the tests...hurray! We pass!

Make sure the code has has good [[Documentation]].

Remove the `@export` tag from the function header and rebuild the documentation (Build -> Document).

### 14. Have an idea for a future improvement?

Open an issue.

### 15. Check the package

This subjects the entire package (including your new code) to a series of rigorous tests and code quality checks. **There should be no ERRORs or WARNINGs.**

### 16. Commit your work

For a long chunk of code, you may want to do this periodically (i.e. not only once at the very end).

### 17 (this has become a long list). Push your work up to the online repository

This will automatically create a branch (name it something sensible), and then trigger tests. Go look at the [Pull Requests](https://github.com/JGCRI/gcamdata/pulls) page.