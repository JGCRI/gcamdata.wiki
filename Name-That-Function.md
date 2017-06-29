When you hit this function, do this...

# Built-in (R and packages) functions

### `melt` and `dcast`

Use `gather` and `spread` respectively, BUT note that many data reshapes are unnecessary in the new data system.

### `rbind` and `cbind`

Use `bind_rows` and `bind_cols` instead.

### `aggregate`

Use `group_by` and `summarise`

### `match`

It depends. For matching GCAM region IDs, and any other operation where you want an error thrown if there's no match, use `left_join_error_no_match`. 

Use `left_join` if it's OK for `NA` values to appear after the join (i.e., you know that everything might not match).

If there are multiple potential matches, and you want only the first one (i.e. replicate the behavior of R's `match`):
```R
y %>%
  distinct(join_var, .keep_all = TRUE) %>%
  right_join(x, by = "join_var")
```
...where `x` and `y` are two data frames. Note that here `join_var` can be one or multiple variables.

Use `inner_join` if you want only the rows that are common to the two data sets (i.e., rows that appear in one data set but not the other will be dropped).

Use `semi_join` if you want to filter a data set to the rows that have matches in another data set, but you don't actually want to add the data from the other data set.  You can think of this as a generalization of the `%in%` operator.  A row is "in" the other data frame if it has a match.

Other cases?

### `merge`

Careful here.



# Data system-specific functions

### `get_water_inputs_for_mapping`

This is now called `set_water_input_name`.

### `interpolate_and_melt`

### `repeat_and_add_vector`

The new function is called `repeat_add_columns` and can operate in a pipeline, e.g. `x %>% repeat_add_columns(y)`.

Specifically, if the old call is
 `repeat_and_add_vector(x, name_of_new_column, y)`
you will likely need to implement as `x %>% repeat_add_columns(tibble::tibble(name_of_new_column = y) )`
The `tibble::tibble` is often required because the new column, `y`, is usually a vector like 
`c("CH4","N2O","NMVOC","NOx","SO2","CO","VOC")` ;
 in this case, leaving out the conversion to `tibble` will cause an error.

`x %>% repeat_add_columns(name_of_new_column = tibble::tibble(y) )` 
and `x %>% repeat_add_columns(name_of_new_column , tibble::tibble(y) )` 
will both also lead to errors.


### `translate_to_full_table`

This can be replaced by a call to `tidyr::complete`. Here's code sample, in which every combination of region & commodity will be included, with missing values assigned to 0:

```R
DATA_FRAME %>% 
  complete(GCAM_region_ID = unique(iso_GCAM_regID$GCAM_region_ID),                                             
           GCAM_commodity = unique(FAO_ag_items_cal_SUA$GCAM_commodity),
           fill = list(value = 0)) 
```

_**Make sure to `ungroup()` data before using `complete`. Otherwise, `complete` will duplicate rows.**_

(Note that instead of writing `tidyr::complete` you can also add `@importFrom tidyr complete` to the function's header, and then just use `complete`.)

### `vecpaste`

This should never be necessary. Apart from the fact that the `collapse` argument to `paste` does this for you, `vecpaste` in the current code base is almost invariably used in conjunction with `match` to find corresponding rows in two data frames.  Use one of the `join` functions above instead. Example from `LA100.0_LDS_preprocessing`:

```R
# This used to be a complicated vecpaste call
L100.LDS_ag_HA_ha %>%
  semi_join(L100.LDS_ag_prod_t, by = c("iso", aglu.GLU, "GTAP_crop")) ->
  L100.LDS_ag_HA_ha
```

### EDGAR_nation

The `EDGAR_nation` file mapped the ISO codes used in the EDGAR data to the ISO codes used in the `iso_GCAM_regID` mapping. Essentially, this file did two things: (1) switched from capital to lower case and (2) changed the Romania iso code from its current (`rou`) to its pre-2002 value (`rom`). Instead of using this file, we are now making these changes explicit. If you have a chunk that uses `EDGAR_nation`, you should use the following three lines of code to go from EDGAR iso to GCAM_region_ID:

```
standardize_iso(col = "ISO_A3") %>%
      change_iso_code('rou', 'rom') %>%
      left_join(iso_GCAM_regID, by = "iso")
```

### set_water_input_name
### rename_SO2
### get_logit_fn_tables
### write_to_all_regions
### set_traded names
### set_years
### add_node_leaf_names
### append_GLU
### replace_GLU

These are all defined in `module-helpers.R`. Note that in some cases the parameters required, and/or their names, may vary slightly from the original versions!
