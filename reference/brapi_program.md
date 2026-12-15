# Get a Single Program by ID

Get a Single Program by ID

## Usage

``` r
brapi_program(con, programDbId)
```

## Arguments

- con:

  A
  [`brapi_connection()`](https://docs.ropensci.org/brapiR2/reference/brapi_connection.md)
  object.

- programDbId:

  Character. The unique program identifier.

## Value

A single-row tibble with program details.

## BrAPI endpoint

`GET /programs/{programDbId}` - see the [v2.1
specification](https://github.com/plantbreeding/BrAPI/blob/V2.1/Specification/BrAPI-Core/Programs/Programs_ProgramDbId_GET_PUT.yaml).

## Examples

``` r
# \donttest{
con <- brapi_connection("https://test-server.brapi.org")
if (brapi_ping(con)) {
  tryCatch({
    programs <- brapi_programs(con)
    if (nrow(programs) > 0) {
      brapi_program(con, programs$programDbId[1])
    }
  }, error = function(e) message(conditionMessage(e)))
}
#> ✔ Server <https://test-server.brapi.org> is reachable.
#> # A tibble: 1 × 12
#>   additionalInfo externalReferences abbreviation commonCropName documentationURL
#>   <list>         <list>             <chr>        <chr>          <chr>           
#> 1 <named list>   <list [1]>         P1           Tomatillo      https://brapi.o…
#> # ℹ 7 more variables: leadPersonDbId <chr>, leadPersonName <chr>,
#> #   objective <chr>, programName <chr>, programType <chr>,
#> #   fundingInformation <chr>, programDbId <chr>
# }
```
