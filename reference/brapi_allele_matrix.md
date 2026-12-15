# Get Allele Matrix

Retrieves genotype calls from the `/allelematrix` endpoint and returns a
tidy tibble with one row per (variant, callSet) combination. The
`/allelematrix` response has a unique structure (2-D pagination, no
`result$data` envelope) so it cannot use the generic
[`brapi_get()`](https://docs.ropensci.org/brapiR2/reference/brapi_get.md).

## Usage

``` r
brapi_allele_matrix(con, variantSetDbId = NULL, ...)
```

## Arguments

- con:

  A
  [`brapi_connection()`](https://docs.ropensci.org/brapiR2/reference/brapi_connection.md)
  object.

- variantSetDbId:

  Character or NULL. Filter by variant set.

- ...:

  Additional query parameters (e.g. `expandHomozygotes`,
  `unknownString`, `sepPhased`, `sepUnphased`).

## Value

A tibble with columns `variantDbId`, `callSetDbId`, `genotype`.

## BrAPI endpoint

`GET /allelematrix` - see the [v2.1
specification](https://github.com/plantbreeding/BrAPI/blob/V2.1/Specification/BrAPI-Genotyping/AlleleMatrix/AlleleMatrix_GET.yaml).

Query parameters the specification defines, which may be passed through
`...`:

`dimensionVariantPage`, `dimensionVariantPageSize`,
`dimensionCallSetPage`, `dimensionCallSetPageSize`.

Both dimensions are paged automatically, `con$page_size` variants by
`con$page_size` call sets at a time, unless a `dimension*PageSize` is
given. Supplying `dimensionVariantPage` or `dimensionCallSetPage`
fetches only that page of that dimension.

## Examples

``` r
# \donttest{
con <- brapi_connection("https://test-server.brapi.org")
if (brapi_ping(con)) {
  tryCatch({
    vsets <- brapi_variant_sets(con)
    if (nrow(vsets) > 0) {
      brapi_allele_matrix(con, variantSetDbId = vsets$variantSetDbId[1])
    }
  }, error = function(e) message(conditionMessage(e)))
}
#> ✔ Server <https://test-server.brapi.org> is reachable.
#> # A tibble: 260 × 3
#>    variantDbId callSetDbId genotype
#>    <chr>       <chr>       <chr>   
#>  1 variant01   callset01   0/0     
#>  2 variant01   callset02   1/0     
#>  3 variant01   callset03   1/0     
#>  4 variant01   callset04   1/0     
#>  5 variant01   callset05   1/0     
#>  6 variant01   callset06   0/0     
#>  7 variant01   callset07   1/0     
#>  8 variant01   callset08   .       
#>  9 variant01   callset09   1/0     
#> 10 variant01   callset10   1/0     
#> # ℹ 250 more rows
# }
```
