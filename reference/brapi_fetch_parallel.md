# Parallel Batch Fetching

Fetches data from multiple BrAPI endpoints or IDs in parallel using the
`furrr` package. Useful for retrieving data across many studies, trials,
or germplasm records simultaneously.

## Usage

``` r
brapi_fetch_parallel(con, .fn, ids, .workers = NULL, ...)
```

## Arguments

- con:

  A
  [`brapi_connection()`](https://docs.ropensci.org/brapiR2/reference/brapi_connection.md)
  object.

- .fn:

  A brapiR2 function to call for each item (e.g. `brapi_study_data`).

- ids:

  Character vector. A set of IDs to iterate over.

- .workers:

  Deprecated. No longer used - the parallel backend is now the caller's
  choice, set via
  [`future::plan()`](https://future.futureverse.org/reference/plan.html)
  before calling this function. Supplying a non-`NULL` value emits a
  deprecation warning and otherwise has no effect.

- ...:

  Additional arguments passed to `.fn`.

## Value

A tibble with results from all IDs combined. A column whose type differs
between IDs becomes character, or a list-column. IDs whose call failed
are listed, with their error messages, in a tibble in the `"failed"`
attribute (zero rows if none failed), and a warning names them.

## Details

This function uses whatever `future` plan is already active when it is
called, and does not set or restore one itself. If you have not called
[`future::plan()`](https://future.futureverse.org/reference/plan.html),
[`furrr::future_map_dfr()`](https://furrr.futureverse.org/reference/future_map.html)
falls back to
[`future::sequential`](https://future.futureverse.org/reference/sequential.html),
so nothing runs in parallel until you set a plan yourself - call
`future::plan(future::multisession, workers = N)` before this function
to fetch in parallel, and `future::plan(future::sequential)` afterwards
to shut the workers back down. Per the future package's best-practices
vignette, choosing the parallel backend is the caller's decision: a
package that sets and restores a plan on every call still mutates
session-wide state the caller did not ask it to touch, and can silently
replace a backend they configured deliberately.

## Examples

``` r
# \donttest{
con <- brapi_connection("https://test-server.brapi.org")
if (brapi_ping(con)) {
  # Set the parallel backend yourself before calling; brapi_fetch_parallel()
  # uses whatever plan is active rather than setting one for you.
  future::plan(future::multisession, workers = 2)
  tryCatch({
    studies <- brapi_studies(con)
    if (nrow(studies) > 0) {
      study_ids <- head(studies$studyDbId, 3)
      all_data <- brapi_fetch_parallel(con, brapi_study_data, study_ids)
    }
  }, error = function(e) message(conditionMessage(e)))
  future::plan(future::sequential) # shut the workers back down when done
}
#> ✔ Server <https://test-server.brapi.org> is reachable.
#> ℹ Fetching 3 items...
#> ! No observations found for study "study1".
#> ℹ Some servers, including the public BrAPI test server (test-server.brapi.org),
#>   ignore the studyDbId filter on /observations. Try `fallback = TRUE` to fetch
#>   all observations and filter them locally.
#> ! No observations found for study "study2".
#> ℹ Some servers, including the public BrAPI test server (test-server.brapi.org),
#>   ignore the studyDbId filter on /observations. Try `fallback = TRUE` to fetch
#>   all observations and filter them locally.
#> ! No observations found for study "study3".
#> ℹ Some servers, including the public BrAPI test server (test-server.brapi.org),
#>   ignore the studyDbId filter on /observations. Try `fallback = TRUE` to fetch
#>   all observations and filter them locally.
#> ✔ Fetched 0 rows from 3 of 3 IDs.
# }
```
