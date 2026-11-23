# Extract headers from a response

- `resp_headers()` retrieves a list of all headers.

- `resp_header()` retrieves a single header.

- `resp_header_exists()` checks if a header is present.

## Usage

``` r
resp_headers(resp, filter = NULL)

resp_header(resp, header, default = NULL)

resp_header_exists(resp, header)
```

## Arguments

- resp:

  A httr2 [response](https://httr2.r-lib.org/dev/reference/response.md)
  object, created by
  [`req_perform()`](https://httr2.r-lib.org/dev/reference/req_perform.md).

- filter:

  A regular expression used to filter the header names. `NULL`, the
  default, returns all headers.

- header:

  Header name (case insensitive).

- default:

  Default value to use if header doesn't exist.

## Value

- `resp_headers()` returns a list.

- `resp_header()` returns a string if the header exists and `NULL`
  otherwise.

- `resp_header_exists()` returns `TRUE` or `FALSE`.

## Examples

``` r
resp <- request("https://httr2.r-lib.org") |> req_perform()
resp |> resp_headers()
#> <httr2_headers>
#> server: GitHub.com
#> content-type: text/html; charset=utf-8
#> last-modified: Tue, 17 Nov 2026 13:38:55 GMT
#> access-control-allow-origin: *
#> etag: W/"6afc58ef-4c24"
#> expires: Mon, 23 Nov 2026 09:43:50 GMT
#> cache-control: max-age=600
#> content-encoding: gzip
#> x-proxy-cache: MISS
#> x-github-request-id: 09D0:2493F6:11C6A4:19425B:6B04087E
#> x-github-edge-region: westus2
#> accept-ranges: bytes
#> date: Mon, 23 Nov 2026 10:20:00 GMT
#> via: 1.1 varnish
#> age: 15
#> x-served-by: cache-bfi-krnt7300081-BFI
#> x-cache: HIT
#> x-cache-hits: 4
#> x-timer: S1795429201.720338,VS0,VE0
#> vary: Accept-Encoding
#> x-fastly-request-id: 53ab81fe174371fb207924c60b0e959b2bf1bfaf
#> content-length: 4860
resp |> resp_headers("x-")
#> <httr2_headers>
#> x-proxy-cache: MISS
#> x-github-request-id: 09D0:2493F6:11C6A4:19425B:6B04087E
#> x-github-edge-region: westus2
#> x-served-by: cache-bfi-krnt7300081-BFI
#> x-cache: HIT
#> x-cache-hits: 4
#> x-timer: S1795429201.720338,VS0,VE0
#> x-fastly-request-id: 53ab81fe174371fb207924c60b0e959b2bf1bfaf

resp |> resp_header_exists("server")
#> [1] TRUE
resp |> resp_header("server")
#> [1] "GitHub.com"
# Headers are case insensitive
resp |> resp_header("SERVER")
#> [1] "GitHub.com"

# Returns NULL if header doesn't exist
resp |> resp_header("this-header-doesnt-exist")
#> NULL
```
