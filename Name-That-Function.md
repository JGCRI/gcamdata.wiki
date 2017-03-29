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

This can be replaced by a call to `tidyr::complete` (Kate/Ben fill in details)

### `vecpaste`

This should never be necessary. 
