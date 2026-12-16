# Crawl Space — Flag Report

## Target

`http://clear-ctf-alb-1073420356.ap-south-1.elb.amazonaws.com`

## Discovery process

1. Requested the home page and inspected the response. The page did not expose the challenge directly.
2. Checked `robots.txt` because the clue says to inspect the outside before opening the door.
3. `robots.txt` disclosed `/internal/` and referenced `/sitemap.xml`.
4. Checked `/sitemap.xml`; it listed `/internal/status`.
5. Requested `/internal/status` and inspected the HTTP response headers.
6. Found this header:

   `X-Request-Trace: 434c4541525f66376167315f3565313030376437`

7. Hex-decoded the header value:

   `434c4541525f66376167315f3565313030376437` → `CLEAR_f7ag1_5e1007d7`

8. Repeated the request to verify the same header and decoded value were returned consistently.

## Flag

`CLEAR_f7ag1_5e1007d7`
