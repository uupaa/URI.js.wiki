# URI.js

URI.js は、URLとパスに関する機能を提供します

- [URLをバラバラに分解](#uriparse)し、[バラバラになった情報からURLを復元](#uribuild)する
- [相対URLを解決し](#uriresolve)、絶対URLに変換する
- [一部が破損しているパスの正規化](#urinormalize)を行う
- [絶対URLの判別](#uriisabsolute)と[相対URLの判別](#uriisrelative)を行う
- [QueryStringの分解](#uriparsequery)と、[バラバラになった情報からQueryStringを復元](#uribuildquery)する
- encodeURIComponent と decodeURIComponent の polyfill 実装の提供

## URLObject

URLObject は、 URI(), URI.pase() が返す URLString を分解した結果を格納した Object です。


```js
var url = "http://user:pass@example.com:8080/dir1/dir2/file.ext?a=b;c=d#fragment";
var urlObject = URI.parse(url);

console.log(JSON.stringify(urlObject, null, 2));

{
  "href": "http://user:pass@example.com:8080/dir1/dir2/file.ext?a=b;c=d#fragment",
  "protocol": "http:",
  "secure": false,
  "auth": "user:pass",
  "hostname": "example.com",
  "port": "8080",
  "path": "/dir1/dir2/file.ext?a=b;c=d#fragment",
  "pathname": "/dir1/dir2/file.ext",
  "search": "?a=b;c=d",
  "fragment": "#fragment",
  "scheme": "http:",
  "origin": "http://example.com:8080",
  "host": "example.com:8080",
  "username": "user",
  "password": "pass",
  "dir": "/dir1/dir2",
  "file": "file.ext",
  "hash": "#fragment",
  "error": false
}
```

URLObject に格納されている情報をまとめると、このようになります。

| key | value | note        |
|---------------|-----------------------|-------------|
| href          | "http://...#fragment" | URI.parse の引数で与えた URL そのものが格納されています |
| protocol      | "http:" | プロトコルです。<br /> `"http:", "https:", "ws:", "wss:"` または 空文字列になります |
| scheme        | "http:" | protocol の別名です |
| origin        | "http://example.com:8080" | プロトコル + ホスト名 + ポート番号です |
| host          | "example.com:8080" | ホスト名 + ポート番号です |
| hostname      | "example.com" | ホスト名です |
| port          | "8080" | ポート番号です。<br />ポート番号が不明な場合は空になります |
| secure        | false  | https か wss で true になります |
| auth          | "user:pass" | username + ":" + password です |
| username      | "user" | Basic認証用のユーザ名です |
| password      | "pass" | Basic認証用のパスワードです |
| path          | "/dir1/dir2/file.ext?a=b;c=d#fragment" | pathname + search + fragment です |
| pathname      | "/dir1/dir2/file.ext" | パス情報です |
| dir           | "/dir1/dir2/"         | ディレクトリパス情報です。<br />先頭はドットやスラッシュで始まる場合があります。<br />パスの末尾は "/" で終わります |
| file          | "file.ext" | ファイル情報です |
| search        | "?a=b;c=d" | QueryString です |
| fragment      | "#fragment" | fragment 情報です。先頭に # が付きます |
| hash          | "#fragment" | fragment の別名 |
| error         | false  | URLが不正な場合に true になります |


## URI
URI(url:URLString):[URLObject][] は、 [URI.parse](#uriparse)(url) の結果を返します。

```js
function URI(url) { // @ret URLString
                    // @ret URLObject - URI.parse(urlString) result
    return URI.parse(url);
}
```

## URI.parse
URI.parse(url:URLString):[URLObject][] は、url を分解し、各要素を格納した URLObject を返します。

URI.parse(url) で生成した URLObject を [URI.build](#uribuild)(urlObject) に渡すことで、元の URL に戻す事ができます。 



```js
function URI_parse(url) { // @arg URLString - absolute url or relative url
                          // @ret URLObject - { href, ... fragment, error }
                          // @desc parse URL
//{@dev
    Valid(Valid.type(url, "String"), URI_parse, "url");
//}@dev

    var m = REGEXP_FILE.exec(url);

    if (m) {
        return _createURLObject({
            "href":     url,
            "protocol": m[1],
            "hostname": "",
            "port":     "",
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
          //"host":     m[2], // user:pass@example.com:8080
            "auth":     m[3],
            "hostname": m[4],
            "port":     m[5] ? m[5] : (PORT_NUMBER[m[1]] || ""),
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
            "protocol": "",
            "hostname": "",
            "port":     "",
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
// URLの分解

obj = URI.parse("http://example.com/dir/file.ext?query=value#hash")
{
  "href": "http://example.com/dir/file.ext?query=value#hash",
  "protocol": "http:",
  "secure": false,
  "auth": "",
  "hostname": "example.com",
  "port": "80",
  "path": "/dir/file.ext?query=value#hash",
  "pathname": "/dir/file.ext",
  "search": "?query=value",
  "fragment": "#hash",
  "scheme": "http:",
  "origin": "http://example.com:80",
  "host": "example.com:80",
  "username": "",
  "password": "",
  "dir": "/dir",
  "file": "file.ext",
  "hash": "#hash",
  "error": false
}
```

```js
// 相対パスの分解

obj = URI.parse("./dir/file.ext?a=b#hash")
{
  "href": "./dir/file.ext?a=b#hash",
  "protocol": "",
  "hostname": "",
  "port": "",
  "path": "./dir/file.ext?a=b#hash",
  "pathname": "./dir/file.ext",
  "search": "?a=b",
  "fragment": "#hash",
  "scheme": "",
  "origin": "",
  "host": "",
  "secure": false,
  "auth": "",
  "username": "",
  "password": "",
  "dir": "./dir",
  "file": "file.ext",
  "hash": "#hash",
  "error": false
}
```

```js
// fileパスの分解

obj = URI.parse("file://localhost/dir/file.ext?a=b#hash")
{
  "href": "file://localhost/dir/file.ext?a=b#hash",
  "protocol": "file:",
  "hostname": "",
  "port": "",
  "path": "/dir/file.ext?a=b#hash",
  "pathname": "/dir/file.ext",
  "search": "?a=b",
  "fragment": "#hash",
  "scheme": "file:",
  "origin": "file://",
  "host": "",
  "secure": false,
  "auth": "",
  "username": "",
  "password": "",
  "dir": "/dir",
  "file": "file.ext",
  "hash": "#hash",
  "error": false
}
```

URI.parse("file://localhost/dir/file.ext?a=b#hash") と  
URI.parse("file:///dir/file.ext?a=b#hash") は、ほぼ同じ結果になります(URLObject.href の値が異なります)。


## URI.build

URI.build(obj:[URLObject][]):URLString は、 [URI.parse](#uriparse) が生成する URLObject の
protocol, hostname, port, username, password, pathname, search, fragement の各プロパテイの情報を元に、URL文字列を生成します。

```js
function URI_build(obj) { // @arg URLObject - { protocol, username, password, hostname, port, pathname, search, fragment }
                          // @ret URLString - "{protocol}//{username:password@}{hostname}{:port}{pathname}{search}{fragment}"
                          // @desc build URL
//{@dev
    Valid(Valid.type(obj, "Object"), URI_build, "obj");
//}@dev

    var protocol = obj["protocol"] || "";
    var username = obj["username"] || "";
    var password = obj["password"] || "";
    var hostname = obj["hostname"] || "";
    var port     = obj["port"]     || "";
    var slash    = "";
    var auth     = "";

    // --- normalize ---
    if (protocol) {
        slash = "//";
        if (!hostname) {
            slash += "/"; // "file://localhost/file" <-> "file:///file"
        }
    }
    if (username && password) {
        auth = username + ":" + password + "@";
    }
    // port number normalize. "http://example.com:80" -> "http://example.com"
    if (!protocol || PORT_NUMBER[protocol] === port) {
        port = "";
    }

    return [
        protocol, slash, auth, hostname,
        port ? (":" + port) : port,
        obj["pathname"] || "/",
        obj["search"]   || "",
        obj["fragment"] || ""
    ].join("");
}
```

```js
var url    = "http://user:pass@example.com:8080/dir1/dir2/file.ext?a=b;c=d#fragment";
var result = URI.build(URI.parse(url));

console.log(url === result); // -> true;
```

## URI.resolve

URI.resolve(url:URLString):URLString は、相対 URL から絶対 URL を生成します。 
ブラウザで表示しているページを基準として、パスを解決します。
 
このメソッドは、Browser 専用です。 WebWorkers, Node.js 環境では機能しません。  

Node.js では、[URL.resolve](http://nodejs.org/api/url.html#url_url_resolve_from_to) で代用してください。

```js
function URI_resolve(url) { // @arg URLString - relative URL or absolute URL
                            // @ret URLString - absolute URL
                            // @desc Convert relative URL to absolute URL.
//{@dev
    Valid(Valid.type(url, "String"), URI_resolve, "url");
//}@dev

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
function URI_normalize(url) { // @arg URLString
                              // @ret URLString
                              // @desc Path normalize.
//{@dev
    Valid(Valid.type(url, "String"), URI_normalize, "url");
//}@dev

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
    obj["pathname"] = (normalizedPath + "/").replace(/\/+/g, "/") + obj["file"];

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
function URI_isAbsolute(url) { // @arg URLString
                               // @ret Boolean - true is absolute url
                               // @desc URL is absolute.
//{@dev
    Valid(Valid.type(url, "String"), URI_isAbsolute, "url");
//}@dev

    var protocols = /^(https?|wss?):/;

    return protocols.test(url) ? REGEXP_URL.test(url)
                               : REGEXP_FILE.test(url);
}
```

## URI.isRelative
URI.isRelative(url):Boolean は、url がスキーム文字列を持たない 相対パス(相対URL) なら true を返します。  
パスが不正な場合は false になることがあります。

```js
function URI_isRelative(url) { // @arg URLString
                               // @ret Boolean - true is relative url
                               // @desc URL is relative.
//{@dev
    Valid(Valid.type(url, "String"), URI_isRelative, "url");
//}@dev

    return REGEXP_URL.test("http://a.a/" + url.replace(/^\/+/, ""));
}
```

## URI.buildQuery

URI.buildQuery(queryObject:URLQueryObject, joint:String = "&"):URLQueryString は、queryObject を joint で結合した QueryString を返します。

```js
function URI_buildQuery(queryObject, // @arg URLQueryObject - { key1: "a", key2: "b", key3: [0, 1] }
                        joint) {     // @arg String = "&"   - joint string "&" or "&amp;" or ";"
                                     // @ret URLQueryString - "key1=a&key2=b&key3=0&key3=1"
                                     // @desc build query string
//{@dev
    Valid(Valid.type(queryObject, "URLQueryObject"), URI_buildQuery, "queryObject");
    Valid(Valid.type(joint, "String|omit"),          URI_buildQuery, "joint");
//}@dev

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


## URI.parseQuery

URI.parseQuery(queryString:URLString|URLQueryString):URLQueryObject は、URLString または QueryString を受け取り、QueryString 部分を分解した URLQueryObject を返します。 

```js
function URI_parseQuery(queryString) { // @arg URLString|URLQueryString - "key1=a;key2=b;key3=0;key3=1"
                                       // @ret URLQueryObject           - { key1: "a", key2: "b", key3: ["0", "1"] }
                                       // @desc parse query string
//{@dev
    Valid(Valid.type(queryString, "URLString|URLQueryString"), URI_parseQuery, "queryString");
//}@dev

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

QueryString に同一のキーが存在する場合は、`{ key: [value, ...] }` の配列にまとめます。
以下の例では、`key=value` と `key=value2` は `{ "key": ["value", "value2"] }` になります。

```js
var queryObject = URI.parseQuery(URI.parse("http://example.com/dir/file.exe?key=value&key=value2#hash").search);

console.log(JSON.stringify(queryObject)); // { "key": ["value", "value2"] } 

URI.buildQuery(queryObject) // "key=value&key=value2"
```


## URI.encode
URI.encode(source:String):String は encodeURIComponent の polyfill です。

あらゆる環境で encodeURIComponent を利用するためのものです。


```js
function URI_encode(source) { // @arg String
                              // @ret String - percent encoded string
                              // @desc encodeURIComponent impl
//{@dev
    Valid(Valid.type(source, "String"), URI_encode, "source");
//}@dev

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
URI.decode(source:String):String は decodeURIComponent の polyfill です。

あらゆる環境で decodeURIComponent を利用するためのものです。


```js
function URI_decode(source) { // @arg String - percent encoded string.
                              // @ret String - decode string.
                              // @throws Error("invalid URI.decode")
                              // @desc decodeURIComponent impl.
//{@dev
    Valid(Valid.type(source, "String"), URI_decode, "source");
//}@dev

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

[URLObject]: #urlobject
