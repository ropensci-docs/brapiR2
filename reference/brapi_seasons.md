# List Seasons

List Seasons

## Usage

``` r
brapi_seasons(con, ...)
```

## Arguments

- con:

  A
  [`brapi_connection()`](https://docs.ropensci.org/brapiR2/reference/brapi_connection.md)
  object.

- ...:

  Additional query parameters (e.g. `year`).

## Value

A tibble with one row per season.

## BrAPI endpoint

`GET /seasons` - see the [v2.1
specification](https://github.com/plantbreeding/BrAPI/blob/V2.1/Specification/BrAPI-Core/Seasons/Seasons_GET_POST.yaml).

Query parameters the specification defines, which may be passed through
`...`:

`seasonDbId`, `season`, `seasonName`, `year`.

## Examples

``` r
# \donttest{
con <- brapi_connection("https://test-server.brapi.org")
if (brapi_ping(con)) {
  tryCatch({
    brapi_seasons(con)
  }, error = function(e) message(conditionMessage(e)))
}
#> ✔ Server <https://test-server.brapi.org> is reachable.
#> # A tibble: 10 × 3
#>    seasonDbId  seasonName  year
#>    <chr>       <chr>      <int>
#>  1 winter_2014 winter      2014
#>  2 winter_2013 winter      2013
#>  3 summer_2012 summer      2012
#>  4 fall_2013   fall        2013
#>  5 fall_2011   fall        2011
#>  6 fall_2012   fall        2012
#>  7 spring_2012 spring      2012
#>  8 spring_2013 spring      2013
#>  9 summer_2013 summer      2013
#> 10 winter_2012 winter      2012
# }
```
