# URI.js

URI.js は、URL を分解し元に戻す機能を提供します。

## URI
URI():URLString は、location.href (現在表示しているページのURL)または空文字列("")を返します。

Browser と WebWorkers が location.href を持っています。  
BLOB URL から動的に生成した WebWorkers は "blob://...." を返します。

```js
URI() // "file://localhost/Users/USER_NAME/path/index.html"
```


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

| property     | value       | URI.build が参照するプロパティ |
|--------------|-------------|-------------------------|
| URLObject.href     | 引数でわたされた url です |  |
| URLObject.protocol | スキーム文字列です。相対パスを指定した場合は、空文字列になります | ◯ |
| URLObject.scheme   | URLObject.protocol と同じです | |
| URLObject.secure   | https://... または wss://... で true になります | |
| URLObject.host     | Basic認証用の文字列 + ホスト名 + ポート番号です | ◯ |
| URLObject.auth     | Basic認証用の文字列("user:password") です | |
| URLObject.hostname | ホスト名です | |
| URLObject.port     | ポート番号です。file:/// や、相対パスを指定した場合は 0 になります | |
| URLObject.path     | ディレクトリ + ファイル + QueryString + Hash です | ◯ |
| URLObject.pathname | ディレクトリ + ファイル です | |
| URLObject.dir      | ディレクトリ です。先頭に . または / が付く場合があります | |
| URLObject.file     | ファイル です | |
| URLObject.search   | QueryString です。先頭に ? が付きます | ◯ |
| URLObject.query    | QueryString を URI.parseQuery で分解した結果のオブジェクトです | |
| URLObject.fragment | Hash です。先頭に # が付きます | ◯ |
| URLObject.error    | URLが不正な場合に true になります | |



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

## URI.resolve

URI.resolve(url:URLString):URLString は、相対 URL から絶対 URL を生成します。 
ブラウザで表示しているページを基準として、パスを解決します。
 
このメソッドは、Browser 専用です。 WebWorkers, Node.js 環境では機能しません。  

Node.js では、[URL.resolve](http://nodejs.org/api/url.html#url_url_resolve_from_to) で代用してください。

```js
function URI_resolve(url) { // @arg URLString: relative URL or absolute URL
                            // @ret URLString: absolute URL
                            // @help: URI.resolve
                            // @desc: Convert relative URL to absolute URL.
    if (URI_isAbsolute(url)) {
        return url;
    }
    if ("document" in global) { // in Browser
        var a = global["document"]["createElement"]("a");

        a["setAttribute"]("href", url);       // <a href="hoge.htm">
        return a["cloneNode"](false)["href"]; // -> "http://example.com/hoge.htm"
    }
    throw new Error("URI.resolve will not work");
}
```

```js
URI.resolve("../a/index.html");
```

## URI.normalize
URI.normalize(url):URLString は、ある程度の url の表記のブレを吸収し、正規化した形の URL を返します。

- トリプルドット(...) は無視します
- ダブルスラッシュやトリプルスラッシュはシングルスラッシュ(/) に変換します

```js
function URI_normalize(url) { // @arg URLString:
                              // @ret URLString:
                              // @help: URI.normalize
                              // @desc: Path normalize.
//{@assert
    _if(!Valid.type(url, "String"), "URI.normalize(url)");
//}@assert

    var obj = URI_parse(url);
    var normalizedPath = obj["dir"].split("/").reduce(function(result, path) {
            if (path === "..") {
                result.pop();
                if (!result.length) {
                    result.unshift("/"); // root dir
                }
            } else if ( !/^\.+$/.test(path) ) {
                result.push(path);
            }
            return result;
        }, []).join("/");

    // tidy slash "///" -> "/"
    var result = (normalizedPath + "/").replace(/\/+/g, "/") + obj["file"];

    obj["pathname"] = result;
    return URI_build(obj);
}
```

```js
URI.normalize("dir/dir2///.//.../a.file") -> "dir/dir2/a.file"
URI.normalize("dir/.../a.file") -> "dir/a.file"
URI.normalize("../../../../a.file") -> "/a.file"
URI.normalize("http://example.com/../../../../a.file") -> "http://example.com/a.file"
URI.normalize("http://example.com/././//./.../a.file") -> "http://example.com/a.file"
```

## URI.isAbsolute
URI.isAbsolute(url):Boolean は、url がスキーム文字列から始まる 絶対 URL なら true を返します。  
URLとして不正な場合は false になることがあります。

```js
function URI_isAbsolute(url) { // @arg URLString:
                               // @ret Boolean: true is absolute url
                               // @help: URI.isAbsolute
                               // @desc: URL is absolute.
    return /^(https?|wss?):/.test(url) ? REGEXP_URL.test(url)
                                       : REGEXP_FILE.test(url);
}
```

## URI.isRelative
URI.isRelative(url):Boolean は、url がスキーム文字列を持たない 相対パス(相対URL) なら true を返します。  
パスが不正な場合は false になることがあります。

```js
function URI_isRelative(url) { // @arg URLString:
                               // @ret Boolean: true is relative url
                               // @help: URI.isRelative
                               // @desc: URL is relative.
    return REGEXP_URL.test("http://a.a/" + url.replace(/^\/+/, ""));
}
```

## URI.buildQuery

URI.buildQuery(queryObject:URLQueryObject, joint:String = "&"):URLQueryString は、queryObject を joint で結合した QueryString を返します。

```js
function URI_buildQuery(queryObject, // @arg URLQueryObject: { key1: "a", key2: "b", key3: [0, 1] }
                        joint) {     // @arg String(= "&"): joint string "&" or "&amp;" or ";"
                                     // @ret URLQueryString: "key1=a&key2=b&key3=0&key3=1"
                                     // @help: URI.buileQuery
                                     // @desc: build query string
    joint = joint || "&";

    var rv = [];

    for (var key in queryObject) {
        var encodedKey = URI["encode"](key);
        var value = queryObject[key];

        if (!Array.isArray(value)) {
            value = [value]; // to Array
        }
        // "key3=0&key3=1"
        for (var token = [], i = 0, iz = value.length; i < iz; ++i) {
            token.push( encodedKey + "=" + URI["encode"](value[i]) );
        }
        rv.push( token.join(joint) );
    }
    return rv.join(joint); // "key1=a&key2=b&key3=0&key3=1"
}
```

```js
var queryObject = URI.parse("http://example.com/dir/file.exe?key=value&key=value2#hash").query;

console.log(JSON.stringify(queryObject)); // { "key": ["value", "value2"] } 

URI.buildQuery(queryObject) // "key=value&key=value2"
```



## URI.parseQuery

URI.parseQuery(queryString:URLString/URLQueryString):URLQueryObject は、URL または QueryString を受け取り、QueryString 部分を分解した URLQueryObject を返します。 

```js
function URI_parseQuery(queryString) { // @arg URLString/URLQueryString: "key1=a;key2=b;key3=0;key3=1"
                                       // @ret URLQueryObject: { key1: "a", key2: "b", key3: ["0", "1"] }
                                       // @help: URI.parseQuery
                                       // @desc: parse query string

    function _parseQuery(_, key, value) {
        var encodedKey   = URI["encode"](key),
            encodedValue = URI["encode"](value);

        if ( rv[encodedKey] ) {
            if ( Array.isArray(rv[encodedKey]) ) {
                rv[encodedKey].push(encodedValue);
            } else {
                rv[encodedKey] = [ rv[encodedKey], encodedValue ];
            }
        } else {
            rv[encodedKey] = encodedValue;
        }
        return "";
    }

    var rv = {};

    if (queryString.indexOf("?") >= 0) {
        // pickup "http://example.com/dir/file.exe?key=value#hash"
        //                                         ~~~~~~~~~
        queryString = queryString.split("?")[1].split("#")[0];
    }
    queryString.replace(/&amp;|&|;/g, ";"). // &amp; or & or ; -> ;
                replace(/(?:([^\=]+)\=([^\;]+);?)/g, _parseQuery);
    return rv;
}
```

```js
var queryObject = URI.parseQuery("http://example.com/dir/file.exe?key=value&key=value2#hash");

console.log(JSON.stringify(queryObject)); // { "key": ["value", "value2"] } 
```


## URI.encode
URI.encode(source:String):String は encodeURIComponent 互換実装です。  
encodeURIComponent が利用できない環境向けに機能を提供します。


```js
function URI_encode(source) { // @arg String:
                              // @ret String: percent encoded string
                              // @help: URI.encode
                              // @desc: encodeURIComponent impl
    function _hex(num) {
        return (num < 16) ? "0" + num.toString(16)  // 0x00 ~ 0x0f
                          :       num.toString(16); // 0x10 ~ 0xff
    }

    var rv = [], i = 0, iz = source.length, c = 0, safe;

    for (; i < iz; ++i) {
        c = source.charCodeAt(i);

        if (c < 0x80) { // encode ASCII(0x00 ~ 0x7f)
            safe = c === 95 ||              // _
                   (c >= 48 && c <=  57) || // 0~9
                   (c >= 65 && c <=  90) || // A~Z
                   (c >= 97 && c <= 122);   // a~z

            if (!safe) {
                safe = c === 33  || // !
                       c === 45  || // -
                       c === 46  || // .
                       c === 126 || // ~
                       (c >= 39 && c <= 42); // '()*
            }
            if (safe) {
                rv.push(source.charAt(i));
            } else {
                rv.push("%", _hex(c));
            }
        } else if (c < 0x0800) { // encode UTF-8
            rv.push("%", _hex(((c >>>  6) & 0x1f) | 0xc0),
                    "%", _hex( (c         & 0x3f) | 0x80));
        } else if (c < 0x10000) { // encode UTF-8
            rv.push("%", _hex(((c >>> 12) & 0x0f) | 0xe0),
                    "%", _hex(((c >>>  6) & 0x3f) | 0x80),
                    "%", _hex( (c         & 0x3f) | 0x80));
        }
    }
    return rv.join("");
}
```


## URI.decode
URI.decode(source:String):String は decodeURIComponent 互換実装です。  
decodeURIComponent が利用できない環境向けに機能を提供します。


```js
function URI_decode(source) { // @arg String: percent encoded string.
                              // @ret String: decode string.
                              // @throws: Error("invalid URI.decode")
                              // @help: URI.decode
                              // @desc: decodeURIComponent impl.
    return source.replace(/(%[\da-f][\da-f])+/g, function(match) {
        var rv = [];
        var ary = match.split("%").slice(1), i = 0, iz = ary.length;
        var a = 0, b = 0, c = 0; // UTF-8 bytes

        for (; i < iz; ++i) {
            a = parseInt(ary[i], 16);

            if (a !== a) { // isNaN(a)
                throw new Error("invalid URI.decode");
            }

            // decode UTF-8
            if (a < 0x80) { // ASCII(0x00 ~ 0x7f)
                rv.push(a);
            } else if (a < 0xE0) {
                b = parseInt(ary[++i], 16);
                rv.push((a & 0x1f) <<  6 | (b & 0x3f));
            } else if (a < 0xF0) {
                b = parseInt(ary[++i], 16);
                c = parseInt(ary[++i], 16);
                rv.push((a & 0x0f) << 12 | (b & 0x3f) << 6
                                         | (c & 0x3f));
            }
        }
        return String.fromCharCode.apply(null, rv);
    });
}
```