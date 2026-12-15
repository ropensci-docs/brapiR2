# List Traits

List Traits

## Usage

``` r
brapi_traits(con, ...)
```

## Arguments

- con:

  A
  [`brapi_connection()`](https://docs.ropensci.org/brapiR2/reference/brapi_connection.md)
  object.

- ...:

  Additional query parameters.

## Value

A tibble with one row per trait.

## BrAPI endpoint

`GET /traits` - see the [v2.1
specification](https://github.com/plantbreeding/BrAPI/blob/V2.1/Specification/BrAPI-Phenotyping/Traits/Traits_GET_POST.yaml).

Query parameters the specification defines, which may be passed through
`...`:

`traitDbId`, `observationVariableDbId`.

## See also

[`brapi_ontologies()`](https://docs.ropensci.org/brapiR2/reference/brapi_ontologies.md)
and
[`brapi_ontology()`](https://docs.ropensci.org/brapiR2/reference/brapi_ontology.md)
to resolve the ontology a trait's `ontologyDbId`/`ontologyReference`
points to.

## Examples

``` r
# \donttest{
con <- brapi_connection("https://test-server.brapi.org")
if (brapi_ping(con)) {
  tryCatch({
    brapi_traits(con)
  }, error = function(e) message(conditionMessage(e)))
}
#> ✔ Server <https://test-server.brapi.org> is reachable.
#> # A tibble: 6 × 16
#>   additionalInfo externalReferences alternativeAbbreviations attribute
#>   <lgl>          <lgl>              <lgl>                    <chr>    
#> 1 NA             NA                 NA                       height   
#> 2 NA             NA                 NA                       height   
#> 3 NA             NA                 NA                       height   
#> 4 NA             NA                 NA                       color    
#> 5 NA             NA                 NA                       height   
#> 6 NA             NA                 NA                       yield    
#> # ℹ 12 more variables: attributePUI <chr>, entity <chr>, entityPUI <chr>,
#> #   mainAbbreviation <chr>, ontologyReference <list>, status <chr>,
#> #   synonyms <lgl>, traitClass <chr>, traitDescription <chr>, traitName <chr>,
#> #   traitPUI <chr>, traitDbId <chr>
# }
```
