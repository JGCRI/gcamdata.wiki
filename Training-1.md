# DSR training part 1

The basic tools for the upcoming data system rewrite (and useful R tools for working with data in other circumstances too!), covering

* pipelines
* tibbles
* dplyr: filtering and selecting data
* tidyr: reshaping data
* dplyr: summarizing data
* dplyr: joining datasets

R packages you will need:

```R
install.packages(c("dplyr", "tidyr"))
install.packages("ggplot2") # optional but helpful
```

In honor of the late [Hans Rosling](https://en.wikipedia.org/wiki/Hans_Rosling), we'll use the `gapminder` dataset today.

```R
install.packages("gapminder")
library(gapminder)
gapminder
library(ggplot2)
ggplot(gapminder, aes(x = continent, y = lifeExp)) +
  geom_boxplot(outlier.colour = "hotpink") +
  geom_jitter(position = position_jitter(width = 0.1, height = 0), alpha = 1/4)
```

## Pipelines

The `magrittr` package (used by both `dplyr` and `tidyr`) provides the `%>%` operator, which allows us to **pipe** an object forward into a function or call expression.

Note that `x %>% f` is _usually_ equivalent to `f(x)`.

```R
print(gapminder)
gapminder %>% print
gagminder %>% head
gapminder %>% head(n=20)
gapminder %>% 
  print %>% 
  summary    # what is non-piped equivalent?
summary(print(gapminder))
```

By default, the left hand expression is put in as the _first argument_ of the right hand expression (rhs). But you can put it into any other position too:

```R
library(ggplot2)
gapminder %>% qplot(gdpPercap, lifeExp, data=., log="xy")
gapminder %>% qplot(gdpPercap, lifeExp, data=., log="xy", color=continent, size=pop)
gapminder %>% qplot(gdpPercap, lifeExp, data=., log="xy", color=year, size=pop)

help("%>%")
```

## Tibbles

Notice when we just do
```R
gapminder
```

only a bit of the data frame prints, whereas if we type `cars` (a built-in dataset) everything scrolls off the screen. Examine:

```R
class(cars)
class(gapminder)
```

Tibbles are a re-imagining of R's venerable data.frame for more convenience and speed:

* Only print first 10 rows and columns that fit on screen
* Subsetting always returns data frame
* Never changes the type of data (no factors)
* Faster in many operations
* Usually (but not always) drop-in substitute

For more information, see `?tibble::tibble`.


## dplyr

The dplyr package uses _verbs_ (functions) to operate on tibbles (data frames).

### filter

Very commonly used.

```R
gapminder %>% filter(country == "Egypt")
gapminder %>% filter(country == "Egypt", year > 2000)
```

**IMPORTANT NOTE AT THIS POINT**. We have `dplyr::filter` but there's also `stats::filter` in base R; similar confusing can exist for other dplyr verbs too. Either **load dplyr last** or **specify** which function you want to use:

```R
gapminder %>% dplyr::filter(country == "Egypt")
stats::filter(Egypt$pop, rep(1/5, 5), sides=2)   # moving average
```

### select

Also extremely useful. Note different notations for selecting columns:

```R
select(gapminder, pop, year)
gapminder %>% select(pop, year)
gapminder %>% select(-lifeExp, -gdpPercap)
gapminder %>% select(-1)
```

There are lots of other cool ways to select columns--see `?select`.

## tidyr

### Reshaping

Let's focus on a single country's data for a bit. Write a pipeline that picks out Egypt data only, removes the `continent` and `country` columns, and assigns the result to a variable `Egypt`.

```R
gapminder %>% 
  filter(country == "Egypt") %>% 
  select(-continent, -country) -> 
  Egypt
```

Put this into long format--where every row is a different observation. For this we use `tidyr::gather`, which asks: what's the data source? Name of variable column (i.e. that will get old names of columns)? Name of data column? And what columns to operate on?

```R
library(tidyr)
Egypt %>% gather(variable, value, lifeExp, pop, gdpPercap)
Egypt %>% 
  gather(variable, value, lifeExp, pop, gdpPercap) %>% 
  print(n=50)

Egypt %>% gather(variable, value, -year)
Egypt %>% 
  gather(variable, value, -year) %>% 
  qplot(year, value, data=.)
Egypt %>% 
  gather(variable, value, -year) %>% 
  qplot(year, value, data=., geom="line") + facet_wrap(~variable, scales="free")

# Experiment. Why do these do what they do?
Egypt %>% gather(variable, value, lifeExp)
Egypt %>% gather(variable, value, -lifeExp)
```

We can also spread our data out into a table form, like what you'd see in a spreadsheet, using `spread`:

```R
Egypt %>% 
  gather(variable, value, -year) %>% 
  spread(year, value)
```

`spread` is easy: it asks, what goes across the new column names? And what's the data column to use?


What (in English) will this do?
```R
gather(cars, variable, value)
```

Look at the build-in `iris` dataset. If we want to `gather` it (convert it to long form)...

* What's the name of the new variable column?
* What's will name of the data column?
* What columns will we operate on?

Try it.


Make a table (years as columns) for the entire gapminder dataset.

```R
gapminder %>% 
  gather(variable, value, -country, -continent, -year) %>% 
  spread(year, value)

gapminder %>% 
  gather(variable, value, -year, -country, -continent) %>% 
  qplot(year, value, data=., geom="line", color=continent, group=country) + facet_wrap(~variable, scales="free")
```

### Uniting, separating, mutating, and renaming

These functions can be very useful.

```R
gapminder %>% unite(coco, country, continent)
gapminder %>% 
  unite(coco, country, continent) %>% 
  separate(coco, into = c("country", "continent"), sep="_", extra="merge")
gapminder %>% mutate(logpop = log(pop))
gapminder %>% rename(population = pop)
```

## dplyr again

### Grouping and summarising


```R
gapminder %>% 
  group_by(country) %>% 
  summarise(max(pop))
gapminder %>% 
  group_by(country) %>% 
  summarise(maxpop = max(pop))

```

We can apply a function to multiple columns, or multiple functions to a column (or both):

```R
gapminder %>% 
  select(-continent, -year) %>% 
  group_by(country) %>% 
  summarise_all(max)
gapminder %>% 
  select(country, pop) %>% 
  group_by(country) %>% 
  summarise_all(max)
gapminder %>% 
  group_by(country) %>% 
  summarise_if(is.numeric, max)

gapminder %>% 
  select(country, pop) %>% 
  group_by(country) %>% 
  summarise_all(funs(min, max, mean))
gapminder %>% 
  select(-year) %>% 
  group_by(country) %>% 
  summarise_if(is.numeric, funs(min, max, mean))
```

Note that each `summarise` operation pops off one grouping level. This makes it easy to, for example, compute the mean population for each country and then the maximum of each mean by continent:

```R
gapminder %>%
  group_by(continent, country) %>%
  summarise(meanpop = mean(pop)) %>%
  summarise(maxmeanpop = max(meanpop))
```

PUT IT ALL TOGETHER! Have folks work this out step by step: we want to summarise min, mean, max for all numeric variables and end up with a table with min-mean-max as columns headers, and variable (gdpPercap, lifeExp, pop) as a column.

```R
gapminder %>% 
  select(-year) %>% 
  group_by(country) %>% 
  summarise_if(is.numeric, funs(min, max, mean)) %>% 
  gather(variable, value, -country) %>% 
  separate(variable, into=c("variable", "stat")) %>% 
  spread(stat, value)
```

### Joins

```
mycontinents <- tibble(continent = c("Africa", "Americas", "Asia", "Europe", "Oceania", "Atlantis"), adjective = c("dry", "new", "big", "old", "wet", "imaginary"))

gapminder %>% left_join(mycontinents)   # why warning?

gapminder %>% mutate(continent = as.character(continent)) %>% left_join(mycontinents)   # notice message

gapminder %>% mutate(continent = as.character(continent)) %>% left_join(mycontinents, by = "continent")   # no message
```

What if the names don't match? We can use `tidyr::rename`, or explicitly tell `dplyr` the matching:

``` 
mycontinents <- tibble(cont = c("Africa", "Americas", "Asia", "Europe", "Oceania", "Atlantis"), 
  adjective = c("dry", "new", "big", "old", "wet", "imaginary"))

gapminder %>% 
  mutate(continent = as.character(continent)) %>% 
  left_join(mycontinents)   # error!

gapminder %>% 
  rename(cont = continent) %>% 
  left_join(mycontinents)

gapminder %>% 
  mutate(continent = as.character(continent)) %>% 
  left_join(mycontinents, by = c("continent" = "cont"))

```

I find `left_join` the most frequently used in a pipeline context, but there are many other types of joins available--see `?left_join`.