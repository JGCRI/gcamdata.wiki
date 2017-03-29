When you hit this function, do this...

# Built-in (R and packages) functions

### `melt` and `dcast`

Use `gather` and `spread` respectively, BUT note that many data reshapes are unnecessary in the new data system.

### `aggregate`

Use `group_by` and `summarise`

### `match`

It depends. For matching GCAM region IDs, and any other operation where you want an error thrown if there's no match, use `left_join_error_no_match`. 

Use `left_join` if it's OK for `NA` values to appear after the join (i.e., you know that everything might not match).

Other cases?

### `merge`

Careful here.



# Data system-specific functions

### `interpolate_and_melt`

### `repeat_and_add_vector`

### `translate_to_full_table`

This can be replaced by a call to `tidyr::complete`. Here's code sample, in which every combination of region & commodity will be included, with missing values assigned to 0:

```R
DATA_FRAME %>% 
  complete(GCAM_region_ID = unique(iso_GCAM_regID$GCAM_region_ID),                                             
           GCAM_commodity = unique(FAO_ag_items_cal_SUA$GCAM_commodity),
           fill = list(value = 0)) 
```

(Note that instead of writing `tidyr::complete` you can also add `@importFrom tidyr complete` to the function's header, and then just use `complete`.)

### `vecpaste`

This should never be necessary. 
