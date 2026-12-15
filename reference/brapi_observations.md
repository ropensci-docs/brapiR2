# List Observations

List Observations

## Usage

``` r
brapi_observations(con, studyDbId = NULL, ...)
```

## Arguments

- con:

  A
  [`brapi_connection()`](https://docs.ropensci.org/brapiR2/reference/brapi_connection.md)
  object.

- studyDbId:

  Character or NULL. Filter by study.

- ...:

  Additional query parameters.

## Value

A tibble with one row per observation (trait measurement).

## BrAPI endpoint

`GET /observations` - see the [v2.1
specification](https://github.com/plantbreeding/BrAPI/blob/V2.1/Specification/BrAPI-Phenotyping/Observations/Observations_GET_POST_PUT.yaml).

Query parameters the specification defines, which may be passed through
`...`:

`observationDbId`, `observationUnitDbId`, `observationVariableDbId`,
`locationDbId`, `seasonDbId`, `observationTimeStampRangeStart`,
`observationTimeStampRangeEnd`.

## Examples

``` r
# \donttest{
con <- brapi_connection("https://test-server.brapi.org")
if (brapi_ping(con)) {
  tryCatch({
    studies <- brapi_studies(con)
    if (nrow(studies) > 0) {
      brapi_observations(con, studyDbId = studies$studyDbId[1])
    }
  }, error = function(e) message(conditionMessage(e)))
}
#> ✔ Server <https://test-server.brapi.org> is reachable.
#> # A tibble: 0 × 0
# }
```
