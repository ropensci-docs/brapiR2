# Search Genotype Calls

Search Genotype Calls

## Usage

``` r
brapi_search_calls(con, variantSetDbIds = NULL, callSetDbIds = NULL, ...)
```

## Arguments

- con:

  A
  [`brapi_connection()`](https://docs.ropensci.org/brapiR2/reference/brapi_connection.md)
  object.

- variantSetDbIds:

  Character vector. Filter by variant set IDs.

- callSetDbIds:

  Character vector. Filter by call set IDs.

- ...:

  Additional search body parameters.

## Value

A tibble of matching genotype calls.

## BrAPI endpoint

`POST /search/calls` - see the [v2.1
specification](https://github.com/plantbreeding/BrAPI/blob/V2.1/Specification/BrAPI-Genotyping/Calls/Search_Calls_POST.yaml).

## Examples

``` r
# \donttest{
con <- brapi_connection("https://test-server.brapi.org")
if (brapi_ping(con)) {
  tryCatch({
    vsets <- brapi_variant_sets(con)
    if (nrow(vsets) > 0) {
      brapi_search_calls(con, variantSetDbIds = vsets$variantSetDbId[1])
    }
  }, error = function(e) message(conditionMessage(e)))
}
#> ✔ Server <https://test-server.brapi.org> is reachable.
#> ℹ Async search started (ID: 703b370a-124f-4ce8-86cd-11b84e57098b). Polling...
#> # A tibble: 260 × 12
#>    additionalInfo callSetDbId callSetName genotype         genotypeValue
#>    <lgl>          <chr>       <chr>       <list>           <chr>        
#>  1 NA             callset01   P2          <named list [1]> 0/0          
#>  2 NA             callset01   P2          <named list [1]> 0/0          
#>  3 NA             callset01   P2          <named list [1]> 0/0          
#>  4 NA             callset01   P2          <named list [1]> 0/0          
#>  5 NA             callset01   P2          <named list [1]> 0/0          
#>  6 NA             callset01   P2          <named list [1]> 0/1          
#>  7 NA             callset01   P2          <named list [1]> 0/1          
#>  8 NA             callset01   P2          <named list [1]> 1/0          
#>  9 NA             callset01   P2          <named list [1]> 1/0          
#> 10 NA             callset01   P2          <named list [1]> 0/0          
#> # ℹ 250 more rows
#> # ℹ 7 more variables: genotypeMetadata <list>, genotype_likelihood <list>,
#> #   phaseSet <chr>, variantDbId <chr>, variantName <chr>, variantSetDbId <chr>,
#> #   variantSetName <chr>
# }
```
