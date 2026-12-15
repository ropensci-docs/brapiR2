# List Crossing Projects

List Crossing Projects

## Usage

``` r
brapi_crossing_projects(con, ...)
```

## Arguments

- con:

  A
  [`brapi_connection()`](https://docs.ropensci.org/brapiR2/reference/brapi_connection.md)
  object.

- ...:

  Additional query parameters.

## Value

A tibble with one row per crossing project.

## BrAPI endpoint

`GET /crossingprojects` - see the [v2.1
specification](https://github.com/plantbreeding/BrAPI/blob/V2.1/Specification/BrAPI-Germplasm/CrossingProjects/CrossingProjects_GET_POST.yaml).

Query parameters the specification defines, which may be passed through
`...`:

`crossingProjectDbId`, `crossingProjectName`, `includePotentialParents`.

## Examples

``` r
# \donttest{
con <- brapi_connection("https://test-server.brapi.org")
if (brapi_ping(con)) {
  tryCatch({
    brapi_crossing_projects(con)
  }, error = function(e) message(conditionMessage(e)))
}
#> ✔ Server <https://test-server.brapi.org> is reachable.
#> # A tibble: 2 × 9
#>   additionalInfo   externalReferences commonCropName crossingProjectDescription
#>   <list>           <list>             <chr>          <chr>                     
#> 1 <named list [1]> <list [1]>         Tomatillo      This is a crossing project
#> 2 <named list [1]> <list [1]>         Tomatillo      This is a crossing project
#> # ℹ 5 more variables: crossingProjectName <chr>, programDbId <chr>,
#> #   programName <chr>, potentialParents <list>, crossingProjectDbId <chr>
# }
```
