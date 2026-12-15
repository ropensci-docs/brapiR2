# Get a Single Ontology by ID

Get a Single Ontology by ID

## Usage

``` r
brapi_ontology(con, ontologyDbId)
```

## Arguments

- con:

  A
  [`brapi_connection()`](https://docs.ropensci.org/brapiR2/reference/brapi_connection.md)
  object.

- ontologyDbId:

  Character. The unique ontology identifier.

## Value

A single-row tibble with ontology details.

## BrAPI endpoint

`GET /ontologies/{ontologyDbId}` - see the [v2.1
specification](https://github.com/plantbreeding/BrAPI/blob/V2.1/Specification/BrAPI-Phenotyping/Ontologies/Ontologies_OntologyDbId_GET_PUT.yaml).

## See also

[`brapi_ontologies()`](https://docs.ropensci.org/brapiR2/reference/brapi_ontologies.md);
[`brapi_traits()`](https://docs.ropensci.org/brapiR2/reference/brapi_traits.md),
[`brapi_scales()`](https://docs.ropensci.org/brapiR2/reference/brapi_scales.md),
[`brapi_methods()`](https://docs.ropensci.org/brapiR2/reference/brapi_methods.md),
and
[`brapi_observation_variables()`](https://docs.ropensci.org/brapiR2/reference/brapi_observation_variables.md)
for the records that reference ontologies.

## Examples

``` r
# \donttest{
con <- brapi_connection("https://test-server.brapi.org")
if (brapi_ping(con)) {
  tryCatch({
    # Look up the ontology the first observation variable refers to
    vars <- brapi_observation_variables(con)
    if (nrow(vars) > 0) {
      brapi_ontology(con, vars$ontologyReference[[1]]$ontologyDbId)
    }
  }, error = function(e) message(conditionMessage(e)))
}
#> ✔ Server <https://test-server.brapi.org> is reachable.
#> # A tibble: 1 × 10
#>   additionalInfo   externalReferences authors copyright      description        
#>   <list>           <lgl>              <chr>   <chr>          <chr>              
#> 1 <named list [1]> NA                 Bob     2017 brapi.org Custom Maize Ontol…
#> # ℹ 5 more variables: documentationURL <chr>, licence <chr>,
#> #   ontologyName <chr>, version <chr>, ontologyDbId <chr>
# }
```
