# URI.js

URI.js は、URL を分解し元に戻す機能を提供します。

## URI
URI():URLString は、location.href (現在表示しているページのURL)または空文字列("")を返します。

Browser と WebWorkers が location.href を持っています。  
BLOB URL から動的に生成した WebWorkers は "blob://...." を返します。

## URI.parse
URI.parse(url:URLString):URLObject は、url を分解し、各要素を格納した URLObject を返します。

URI.parse(url) で生成した URLObject を [URI.build](#URI.build)(object) に渡すことで、元の URL に戻す事ができます。 

```js
URI.parse("http://user:pass@example.com:8080/dir1/dir2/file.ext?a=b;c=d#fragment");
{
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
    query:       - URLQueryObject: { a: "b", c: "d" }
    fragment:    - String:  "#fragment"
    error:       - Boolean: true is error(invalid URL)
}
```

| property     | value       |
|--------------|-------------|
| URLObject.href     | 引数でわたされた url  |
| URLObject.protocol | スキーム文字列です。相対パスを指定した場合は、空文字列になります |
| URLObject.scheme   | URLObject.protocol と同じです |
| URLObject.secure   | https://... または wss://... で true になります |
| URLObject.host     | Basic認証用の文字列 + ホスト名 + ポート番号です |
| URLObject.auth     | Basic認証用の文字列("user:password") です |
| URLObject.hostname | ホスト名です |
| URLObject.port     | ポート番号です。file:/// や、相対パスを指定した場合は 0 になります |
| URLObject.path     | ディレクトリ + ファイル + QueryString + Hash です |
| URLObject.pathname | ディレクトリ + ファイル です |
| URLObject.dir      | ディレクトリ です。先頭に . または / が付く場合があります |
| URLObject.file     | ファイル です |
| URLObject.search   | QueryString です。先頭に ? が付きます |
| URLObject.query    | QueryString を URI.parseQuery で分解した結果のオブジェクトです |
| URLObject.fragment | Hash です。先頭に # が付きます |
| URLObject.file     | ファイル です |
| URLObject.error    | URLが不正な場合に true になります |



```js
function URI_parse(url) { // @arg URLString: absolute url or relative url
                          // @ret URLObject: { href, ... fragment, error }
                          // @help: URI.parse
                          // @desc: parse URL
    var m = REGEXP_FILE.exec(url);

    if (m) {
        return _createURLObject({
            "href":     url,
            "protocol": m[1],
            "path":    (m[2] || "") + (m[3] || "") + (m[4] || ""),
            "pathname": m[2],
            "search":   m[3],
            "fragment": m[4]
        });
    }
    m = REGEXP_URL.exec(url);
    if (m) {
        return _createURLObject({
            "href":     url,
            "protocol": m[1],
            "secure":   m[1] === "https:" || m[1] === "wss:",
            "host":     m[2],
            "auth":     m[3],
            "hostname": m[4],
            "port":     m[5] ? +m[5] : (PORT_NUMBER[m[1]] || 0),
            "path":    (m[6] || "") + (m[7] || "") + (m[8] || ""),
            "pathname": m[6],
            "search":   m[7],
            "fragment": m[8]
        });
    }
    m = REGEXP_PATH.exec(url);
    if (m) {
        return _createURLObject({
            "href":     url,
            "path":    (m[1] || "") + (m[2] || "") + (m[3] || ""),
            "pathname": m[1],
            "search":   m[2],
            "fragment": m[3]
        });
    }
    return _createURLObject({ "href": url, "pathname": url, "error": true });
}
```

```js
obj = URI.parse("http://example.com/dir/file.ext?query=value#hash")
{
  auth: "",
  dir: "/dir",
  error: false,
  file: "file.ext",
  fragment: "#hash",
  host: "example.com",
  hostname: "example.com",
  href: "http://example.com/dir/file.ext?query=value#hash",
  path: "/dir/file.ext?query=value#hash",
  pathname: "/dir/file.ext",
  port: 80,
  protocol: "http:",
  query: { query: "value },
  scheme: "http:",
  search: "?query=value",
  secure: false
}
```

```js
obj = URI.parse("./dir/file.ext?a=b#hash")
{
  auth: "",
  dir: "./dir",
  error: false,
  file: "file.ext",
  fragment: "#hash",
  host: "",
  hostname: "",
  href: "./dir/file.ext?a=b#hash",
  path: "./dir/file.ext?a=b#hash",
  pathname: "./dir/file.ext",
  port: 0,
  protocol: "",
  query: { a: "b" }
  scheme: "",
  search: "?a=b",
  secure: false
}
```

```js
obj = URI.parse("file://localhost/dir/file.ext?a=b#hash")
{
  auth: "",
  dir: "/dir",
  error: false,
  file: "file.ext",
  fragment: "#hash",
  host: "",
  hostname: "",
  href: "file://localhost/dir/file.ext?a=b#hash",
  path: "/dir/file.ext?a=b#hash",
  pathname: "/dir/file.ext",
  port: 0,
  protocol: "file:",
  query: { a: "b" },
  scheme: "file:",
  search: "?a=b",
  secure: false,
}
```

URI.parse("file://localhost/dir/file.ext?a=b#hash") と  
URI.parse("file:///dir/file.ext?a=b#hash") は同じ結果になります。

QueryString に同じキーを指定すると、 URLObject.query が配列になります
```js
obj = URI.parse("http://example.com/?a=b&a=c")
{
  auth: "",
  dir: "",
  error: false,
  file: "",
  fragment: "",
  host: "example.com",
  hostname: "example.com",
  href: "http://example.com/?a=b&a=c",
  path: "/?a=b&a=c",
  pathname: "/",
  port: 80,
  protocol: "http:",
  query: { a: ["b", "c"] }  ← ここです
  scheme: "http:",
  search: "?a=b&a=c",
  secure: false
}
```

## URI.build

URI.build(obj:URLObject):URLString は、 [URI.parse](#URI.parse) が生成する URLObject を元に、URL文字列を生成します。

以下のプロパティを参照し文字列化します。

| property |              |
|----------|--------------|
| protocol |              |
| host     |              |
| pathname |              |
| search   |              |
| fragment |              |

```js
URI.parse("http://user:pass@example.com:8080/dir1/dir2/file.ext?a=b;c=d#fragment");
{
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
    query:       - URLQueryObject: { a: "b", c: "d" }
    fragment:    - String:  "#fragment"
    error:       - Boolean: true is error(invalid URL)
}

URI.build(urlObject); // -> http://user:pass@example.com:8080/dir1/dir2/file.ext?a=b;c=d#fragment
```
