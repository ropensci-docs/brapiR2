# List Germplasm

List Germplasm

## Usage

``` r
brapi_germplasm(con, ...)
```

## Arguments

- con:

  A
  [`brapi_connection()`](https://docs.ropensci.org/brapiR2/reference/brapi_connection.md)
  object.

- ...:

  Additional query parameters (e.g. `commonCropName`, `germplasmName`,
  `studyDbId`).

## Value

A tibble with one row per germplasm accession.

## BrAPI endpoint

`GET /germplasm` - see the [v2.1
specification](https://github.com/plantbreeding/BrAPI/blob/V2.1/Specification/BrAPI-Germplasm/Germplasm/Germplasm_GET_POST.yaml).

Query parameters the specification defines, which may be passed through
`...`:

`accessionNumber`, `collection`, `binomialName`, `genus`, `species`,
`synonym`, `parentDbId`, `progenyDbId`.

## Examples

``` r
# \donttest{
con <- brapi_connection("https://test-server.brapi.org")
if (brapi_ping(con)) {
  tryCatch({
    brapi_germplasm(con)
  }, error = function(e) message(conditionMessage(e)))
}
#> ✔ Server <https://test-server.brapi.org> is reachable.
#> # A tibble: 0 × 0
# }
```
