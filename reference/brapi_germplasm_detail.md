# Get a Single Germplasm by ID

Get a Single Germplasm by ID

## Usage

``` r
brapi_germplasm_detail(con, germplasmDbId)
```

## Arguments

- con:

  A
  [`brapi_connection()`](https://docs.ropensci.org/brapiR2/reference/brapi_connection.md)
  object.

- germplasmDbId:

  Character. The unique germplasm identifier.

## Value

A single-row tibble with germplasm details.

## BrAPI endpoint

`GET /germplasm/{germplasmDbId}` - see the [v2.1
specification](https://github.com/plantbreeding/BrAPI/blob/V2.1/Specification/BrAPI-Germplasm/Germplasm/Germplasm_GermplasmDbId_GET_PUT.yaml).

## Examples

``` r
# \donttest{
con <- brapi_connection("https://test-server.brapi.org")
if (brapi_ping(con)) {
  tryCatch({
    germplasm <- brapi_germplasm(con)
    if (nrow(germplasm) > 0) {
      brapi_germplasm_detail(con, germplasm$germplasmDbId[1])
    }
  }, error = function(e) message(conditionMessage(e)))
}
#> ✔ Server <https://test-server.brapi.org> is reachable.
# }
```
