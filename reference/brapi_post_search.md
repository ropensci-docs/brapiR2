# Call Any BrAPI Search Endpoint

The companion to
[`brapi_get()`](https://docs.ropensci.org/brapiR2/reference/brapi_get.md)
for the POST `/search/{entity}` endpoints, which take a filter body
rather than query parameters and may run asynchronously. Use it for
search endpoints brapiR2 does not wrap, or for filter fields a named
search function does not expose.

## Usage

``` r
brapi_post_search(
  con,
  endpoint,
  body = list(),
  poll_interval = 2,
  max_polls = 30L
)
```

## Arguments

- con:

  A
  [`brapi_connection()`](https://docs.ropensci.org/brapiR2/reference/brapi_connection.md)
  object.

- endpoint:

  Character. The search endpoint, with or without a leading slash (for
  example `"/search/germplasm"`).

- body:

  Named list. The search request body. Filter fields are sent as JSON
  arrays, as BrAPI expects, even when you supply a single value.

- poll_interval:

  Numeric. Seconds between polling attempts for an asynchronous search.
  Default 2.

- max_polls:

  Integer. Maximum polling attempts before giving up. Default 30.

## Value

A tibble of search results.

## Asynchronous searches

A server may answer immediately with the results, or with HTTP 202 and a
`searchResultsDbId` to be polled until the results are ready. Both are
handled here; the polling happens inside the call and you get the
finished results either way. Results spanning several pages are fetched
page by page and returned together.

## Return shape

As with
[`brapi_get()`](https://docs.ropensci.org/brapiR2/reference/brapi_get.md),
the response passes through the same parser the named functions use. A
well-formed BrAPI result returns one row per record; an unusual one may
need reshaping yourself.

## See also

[`brapi_get()`](https://docs.ropensci.org/brapiR2/reference/brapi_get.md)
for the GET endpoints.

## Examples

``` r
# \donttest{
con <- brapi_connection("https://test-server.brapi.org")
if (brapi_ping(con)) {
  tryCatch({
    brapi_post_search(con, "/search/germplasm",
                      body = list(germplasmNames = "Tomatillo Fantastico"))
  }, error = function(e) message(conditionMessage(e)))
}
#> ✔ Server <https://test-server.brapi.org> is reachable.
#> # A tibble: 0 × 0
# }
```
