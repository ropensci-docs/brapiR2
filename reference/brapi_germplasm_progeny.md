# Get Germplasm Progeny

Get Germplasm Progeny

## Usage

``` r
brapi_germplasm_progeny(con, germplasmDbId, ...)
```

## Arguments

- con:

  A
  [`brapi_connection()`](https://docs.ropensci.org/brapiR2/reference/brapi_connection.md)
  object.

- germplasmDbId:

  Character. The unique germplasm identifier.

- ...:

  Additional query parameters.

## Value

A single-row tibble of the germplasm's pedigree node, with `progeny` as
a list-column of a tidy tibble of descendants. See
[`brapi_pedigree()`](https://docs.ropensci.org/brapiR2/reference/brapi_pedigree.md),
which this function calls.

## BrAPI endpoint

`GET /pedigree` - see the [v2.1
specification](https://github.com/plantbreeding/BrAPI/blob/V2.1/Specification/BrAPI-Germplasm/Pedigree/Pedigree_GET_POST_PUT.yaml).

Query parameters the specification defines, which may be passed through
`...`:

`accessionNumber`, `collection`, `familyCode`, `binomialName`, `genus`,
`species`, `synonym`, `includeParents`, `includeSiblings`,
`includeProgeny`, `includeFullTree`, `pedigreeDepth`, `progenyDepth`.

## Examples

``` r
# \donttest{
con <- brapi_connection("https://test-server.brapi.org")
if (brapi_ping(con)) {
  tryCatch({
    germplasm <- brapi_germplasm(con)
    if (nrow(germplasm) > 0) {
      brapi_germplasm_progeny(con, germplasm$germplasmDbId[1])
    }
  }, error = function(e) message(conditionMessage(e)))
}
#> ✔ Server <https://test-server.brapi.org> is reachable.
# }
```
