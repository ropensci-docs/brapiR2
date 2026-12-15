# List People

List People

## Usage

``` r
brapi_people(con, ...)
```

## Arguments

- con:

  A
  [`brapi_connection()`](https://docs.ropensci.org/brapiR2/reference/brapi_connection.md)
  object.

- ...:

  Additional query parameters.

## Value

A tibble with one row per person.

## BrAPI endpoint

`GET /people` - see the [v2.1
specification](https://github.com/plantbreeding/BrAPI/blob/V2.1/Specification/BrAPI-Core/People/People_GET_POST.yaml).

Query parameters the specification defines, which may be passed through
`...`:

`firstName`, `lastName`, `personDbId`, `userID`.

## Examples

``` r
# \donttest{
con <- brapi_connection("https://test-server.brapi.org")
if (brapi_ping(con)) {
  tryCatch({
    brapi_people(con)
  }, error = function(e) message(conditionMessage(e)))
}
#> ✔ Server <https://test-server.brapi.org> is reachable.
#> # A tibble: 12 × 11
#>    additionalInfo description emailAddress externalReferences firstName lastName
#>    <list>         <chr>       <chr>        <list>             <chr>     <chr>   
#>  1 <NULL>         Breeder     b.breeder@b… <NULL>             Bonnie    Breeder 
#>  2 <named list>   Example Pe… bob@bob.com  <list [1]>         Bob       Roberts…
#>  3 <NULL>         Program Di… bob@bob.com  <NULL>             Bob       Roberts…
#>  4 <NULL>         Breeder     e.breeder@b… <NULL>             Eve       Breeder 
#>  5 <NULL>         Breeder     c.breeder@b… <NULL>             Chris     Breeder 
#>  6 <NULL>         Breeder     d.breeder@b… <NULL>             Dave      Breeder 
#>  7 <NULL>         Program Di… bob@bob.com  <NULL>             Bob       Roberts…
#>  8 <NULL>         Breeder     e.breeder@b… <NULL>             Eve       Breeder 
#>  9 <named list>   Example Pe… rob@bob.com  <list [1]>         Rob       Roberts…
#> 10 <NULL>         List Owner… bob@bob.com  <NULL>             Bob       Roberts…
#> 11 <NULL>         Breeder     a.breeder@b… <NULL>             Alan      Breeder 
#> 12 <NULL>         Program Di… bob@bob.com  <NULL>             Bob       Roberts…
#> # ℹ 5 more variables: mailingAddress <chr>, middleName <chr>,
#> #   phoneNumber <chr>, userID <chr>, personDbId <chr>
# }
```
