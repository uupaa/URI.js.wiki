# URI.js

URI.js は、URL を分解し元に戻す機能を提供します。  
扱えるURLは、絶対URL, 相対パス, fileスキームのパスです。 

```js
var uriObject = URI.parse("http://user:pass@example.com:8080/dir1/dir2/file.ext?a=b;c=d#fragment");

uriObject = {
    href:        - String:  "http://user:pass@example.com:8080/dir1/dir2/file.ext?a=b;c=d#fragment"
    protocol:    - String:  "http:"
    scheme:      - String:  "http:"
    secure:      - Boolean: false
    host:        - String:  "user:pass@example.com:8080". [!] has auth information
    auth:        - String:  "user:pass"
    hostname:    - String:  "example.com"
    port:        - Number:  8080
    path:        - String:  "/dir1/dir2/file.ext?a=b;c=d#fragment"
    pathname:    - String:  "/dir1/dir2/file.ext"
    dir:         - String:  "/dir1/dir2/"                 [!] has last slash
    file:        - String:  "file.ext"
    search:      - String:  "?a=b;c=d"
    query:       - URIQueryObject: { a: "b", c: "d" }
    fragment:    - String:  "#fragment"
    error:       - Boolean: true is error(invalid uriString)
};

console.log( URI.build(uriObject) );
    // -> http://user:pass@example.com:8080/dir1/dir2/file.ext?a=b;c=d#fragment
```


## URI.parse
URI.parse(url:

ここから続き書く

