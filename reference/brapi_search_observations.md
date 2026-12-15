# Search Observations

Search Observations

## Usage

``` r
brapi_search_observations(
  con,
  studyDbIds = NULL,
  observationVariableDbIds = NULL,
  ...
)
```

## Arguments

- con:

  A
  [`brapi_connection()`](https://docs.ropensci.org/brapiR2/reference/brapi_connection.md)
  object.

- studyDbIds:

  Character vector. Filter by study IDs.

- observationVariableDbIds:

  Character vector. Filter by variable IDs.

- ...:

  Additional search body parameters.

## Value

A tibble of matching observations.

## BrAPI endpoint

`POST /search/observations` - see the [v2.1
specification](https://github.com/plantbreeding/BrAPI/blob/V2.1/Specification/BrAPI-Phenotyping/Observations/Search_Observations_POST.yaml).

## Examples

``` r
# \donttest{
con <- brapi_connection("https://test-server.brapi.org")
if (brapi_ping(con)) {
  tryCatch({
    studies <- brapi_studies(con)
    if (nrow(studies) > 0) {
      brapi_search_observations(con, studyDbIds = studies$studyDbId[1])
    }
  }, error = function(e) message(conditionMessage(e)))
}
#> ✔ Server <https://test-server.brapi.org> is reachable.
#> # A tibble: 0 × 0
# }
```
