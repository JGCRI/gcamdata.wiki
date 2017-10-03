In GCAM the "coefficient" of any technology and input simply represents the ratio between units of input and units of output.*

The units of the "output" of any technology are indicated in the tag `output-unit` specified in the corresponding `A*.sector.csv` file. For the most part, this is also a reliable source of the input unit, but in some cases, different inputs may have different units–e.g., cement takes inputs of limestone (Mt) and heat (EJ). 

The failsafe way of determining the model's units of any input is to find the `supplysector` or `resource` of the same name and check its output unit. For example, fertilizer's output unit is Mt and inputs are EJ, so the (input-output) coefficient is EJ/Mt, which we simplify** to GJ/kg. 

\* The one exception to this is the infamous "tranTechnology", in which...  
** By a factor of 9. GCAM's standard of simplifying indicators by powers of 9 comes from the order of magnitude of the global population.