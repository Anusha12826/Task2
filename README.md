**LAB 1**

**Task1.1**
Request URL  -https://gmrit.edu.in/du/
Request method-GET
Status code-200 OK
cache-control-no-store, no-cache, must-revalidate
content-type-text/html; charset=UTF-8
server-Apache


**Task1.2**
C:\Users\kondr>curl -v http://example.com
* Host example.com:80 was resolved.
* IPv6: (none)
* IPv4: 172.66.147.243, 104.20.23.154
*   Trying 172.66.147.243:80...
* Established connection to example.com (172.66.147.243 port 80) from 10.128.194.37 port 60601
* using HTTP/1.x
> GET / HTTP/1.1
> Host: example.com
> User-Agent: curl/8.23.0
> Accept: */*
>
* Request completely sent off
< HTTP/1.1 200 OK
< Date: Tue, 15 Dec 2026 06:18:29 GMT
< Content-Type: text/html; charset=utf-8
< Transfer-Encoding: chunked
< Connection: keep-alive
< Server: cloudflare
< Last-Modified: Sat, 12 Dec 2026 13:58:34 GMT
< Allow: GET, HEAD
< Accept-Ranges: bytes
< Age: 7
< cf-cache-status: HIT
< CF-RAY: a6a354cceda5dc41-SIN
< alt-svc: h3=":443"; ma=86400
<
<!doctype html><html lang=en><head><meta charset=utf-8><link rel=icon href=data:,><meta name=viewport content="width=device-width,initial-scale=1"><title>Example Domain</title><style>html{color-scheme:light dark;background:light-dark(#eee,#222)}body{font:16px/1.6 system-ui,sans-serif;max-width:26em;margin:auto;padding:25vh 2em 2em;text-align:center}</style></head><body><p>This domain is for use in documentation examples without needing permission. This is not a service; avoid relying on it for testing and monitoring purposes.</p><script src=/s.js></script></body></html>
* Connection #0 to host example.com:80 left intact

C:\Users\kondr>curl -I http://example.com
HTTP/1.1 200 OK
Date: Tue, 15 Dec 2026 06:19:44 GMT
Content-Type: text/html; charset=utf-8
Connection: keep-alive
Server: cloudflare
Last-Modified: Sat, 12 Dec 2026 13:58:34 GMT
Allow: GET, HEAD
Accept-Ranges: bytes
Age: 1
cf-cache-status: HIT
CF-RAY: a6a356a2eb35cded-SIN
alt-svc: h3=":443"; ma=86400


C:\Users\kondr>curl -v -X POST -d "name=Ali" \     http://httpbin.org/post
Note: Unnecessary use of -X or --request, POST is already inferred.
* URL rejected: Bad hostname
curl: (3) URL rejected: Bad hostname
Note: Unnecessary use of -X or --request, POST is already inferred.
* Host httpbin.org:80 was resolved.
* IPv6: (none)
* IPv4: 54.172.45.38, 3.221.253.123, 44.209.237.184
*   Trying 54.172.45.38:80...
*   Trying 3.221.253.123:80...
* Established connection to httpbin.org (54.172.45.38 port 80) from 10.128.194.37 port 52568
* using HTTP/1.x
> POST /post HTTP/1.1
> Host: httpbin.org
> User-Agent: curl/8.23.0
> Accept: */*
> Content-Length: 8
> Content-Type: application/x-www-form-urlencoded
>
* upload completely sent off: 8 bytes
< HTTP/1.1 200 OK
< access-control-allow-credentials: true
< access-control-allow-origin: *
< access-control-expose-headers: Retry-After, RateLimit, RateLimit-Policy, WWW-Authenticate
< content-length: 367
< content-type: application/json
< x-content-type-options: nosniff
< date: Tue, 15 Dec 2026 06:20:10 GMT
<
{
  "args": {},
  "headers": {
    "Accept": "*/*",
    "Content-Length": "8",
    "Content-Type": "application/x-www-form-urlencoded",
    "Host": "httpbin.org",
    "User-Agent": "curl/8.23.0"
  },
  "method": "POST",
  "origin": "157.50.154.214",
  "url": "http://httpbin.org/post",
  "data": "",
  "files": {},
  "form": {
    "name": "Ali"
  },
  "json": null
}
* Connection #0 to host httpbin.org:80 left intact

C:\Users\kondr>
