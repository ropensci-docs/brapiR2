# List Scales

List Scales

## Usage

``` r
brapi_scales(con, ...)
```

## Arguments

- con:

  A
  [`brapi_connection()`](https://docs.ropensci.org/brapiR2/reference/brapi_connection.md)
  object.

- ...:

  Additional query parameters.

## Value

A tibble with one row per scale definition.

## BrAPI endpoint

`GET /scales` - see the [v2.1
specification](https://github.com/plantbreeding/BrAPI/blob/V2.1/Specification/BrAPI-Phenotyping/Scales/Scales_GET_POST.yaml).

Query parameters the specification defines, which may be passed through
`...`:

`scaleDbId`, `observationVariableDbId`.

## See also

[`brapi_ontologies()`](https://docs.ropensci.org/brapiR2/reference/brapi_ontologies.md)
and
[`brapi_ontology()`](https://docs.ropensci.org/brapiR2/reference/brapi_ontology.md)
to resolve the ontology a scale's `ontologyDbId`/`ontologyReference`
points to.

## Examples

``` r
# \donttest{
con <- brapi_connection("https://test-server.brapi.org")
if (brapi_ping(con)) {
  tryCatch({
    brapi_scales(con)
  }, error = function(e) message(conditionMessage(e)))
}
#> ✔ Server <https://test-server.brapi.org> is reachable.
#> # A tibble: 5 × 10
#>   additionalInfo externalReferences dataType  decimalPlaces units     
#>   <lgl>          <lgl>              <chr>             <int> <chr>     
#> 1 NA             NA                 Numerical             1 cm        
#> 2 NA             NA                 Numerical             2 cm        
#> 3 NA             NA                 Numerical             1 cm        
#> 4 NA             NA                 Numerical             1 kg/hectare
#> 5 NA             NA                 Code                 NA color code
#> # ℹ 5 more variables: ontologyReference <list>, scaleName <chr>,
#> #   scalePUI <chr>, validValues <list>, scaleDbId <chr>
# }
```
