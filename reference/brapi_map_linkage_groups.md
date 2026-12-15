# List the Linkage Groups of a Genome Map

A linkage group is BrAPI's generic term for a named section of a map -
it may represent a chromosome, a scaffold, or a generic linkage group.

## Usage

``` r
brapi_map_linkage_groups(con, mapDbId)
```

## Arguments

- con:

  A
  [`brapi_connection()`](https://docs.ropensci.org/brapiR2/reference/brapi_connection.md)
  object.

- mapDbId:

  Character. The unique genome map identifier.

## Value

A tibble with one row per linkage group on the map.

## BrAPI endpoint

`GET /maps/{mapDbId}/linkagegroups` - see the [v2.1
specification](https://github.com/plantbreeding/BrAPI/blob/V2.1/Specification/BrAPI-Genotyping/GenomeMaps/Maps_MapDbId_LinkageGroups_GET.yaml).

## Examples

``` r
# \donttest{
con <- brapi_connection("https://test-server.brapi.org")
if (brapi_ping(con)) {
  tryCatch({
    maps <- brapi_maps(con)
    if (nrow(maps) > 0) {
      brapi_map_linkage_groups(con, maps$mapDbId[1])
    }
  }, error = function(e) message(conditionMessage(e)))
}
#> ✔ Server <https://test-server.brapi.org> is reachable.
#> # A tibble: 1 × 4
#>   additionalInfo   linkageGroupName markerCount maxPosition
#>   <list>           <chr>                  <int>       <int>
#> 1 <named list [1]> Chromosome 1               3    50000000
# }
```
