# Search Germplasm

Performs a BrAPI search for germplasm records matching the given
criteria.

## Usage

``` r
brapi_search_germplasm(
  con,
  germplasmNames = NULL,
  germplasmDbIds = NULL,
  commonCropNames = NULL,
  ...
)
```

## Arguments

- con:

  A
  [`brapi_connection()`](https://docs.ropensci.org/brapiR2/reference/brapi_connection.md)
  object.

- germplasmNames:

  Character vector. Filter by germplasm names.

- germplasmDbIds:

  Character vector. Filter by database IDs.

- commonCropNames:

  Character vector. Filter by crop name.

- ...:

  Additional body parameters for the search request.

## Value

A tibble of matching germplasm records.

## BrAPI endpoint

`POST /search/germplasm` - see the [v2.1
specification](https://github.com/plantbreeding/BrAPI/blob/V2.1/Specification/BrAPI-Germplasm/Germplasm/Search_Germplasm_POST.yaml).

## Examples

``` r
# \donttest{
con <- brapi_connection("https://test-server.brapi.org")
if (brapi_ping(con)) {
  tryCatch({
    brapi_search_germplasm(con, commonCropNames = "Tomatillo")
  }, error = function(e) message(conditionMessage(e)))
}
#> ✔ Server <https://test-server.brapi.org> is reachable.
#> # A tibble: 0 × 0
# }
```
