## Namespace

Entity of URI module is located in the global.WebModule.URI.  
If you want [publish to global namespace](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global).

> URI モジュールの実体は、global.WebModule.URI にあります。  
> [global 名前空間に直接公開](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global)する事もできます。その場合は global.URI でもアクセス可能になります。

## API

- [URI](#url) - URL を分解します
- [URI.isValid](#uriisvalid) - URL が valid なら true を返します
- [URI.parse](#uriparse) - URL を分解します
- [URI.build](#uribuild) - URL を合成します
- [URI.match](#urimatch) - URL の一部がマッチする場合に true を返します
- [URI.getDir](#urigetdir) - URL の pathname からディレクトリを取り出します
- [URI.getExt](#urigetext) - URL の pathname からファイルの拡張子を取り出します
- [URI.getFileExt](#urigetfileext) - URL の pathname からファイル名と拡張子を取り出します
- [URI.resolve](#uriresolve) - 相対 URL から絶対 URL を生成します
- [URI.normalize](#urinormalize) - URL を正規化します
- [URI.isBlob](#uriisblob) - BlobURL で true を返します
- [URI.getBaseURL](#urigetbaseurl) - URL を分解し URIObject.origin + URIObject.dir + "/" を返します
- [URI.isAbsolute](#uriisabsolute) - 絶対 URL なら true を返します
- [URI.isRelative](#uriisrelative) - 相対 URL なら true を返します
- [URI.buildQuery](#uribuildquery) - QueryString を合成します
- [URI.parseQuery](#uriparsequery) - QueryString を分解します
- [URI.getProtocol](#urigetprotocol) - Protocol を取得します
- [URI.addCacheBustingKeyword](#uriaddcachebustingkeyword) - URLをユニークにするためのキーワードをQueryStringに追加します

## URI
URI(**url**:URLString):URLObject は、 [URI.parse](#uriparse)(url) の結果を返します。

## URI.parse
URI.parse(**url**:URLString):URLObject は、**url** を分解し、**url** の各要素を格納した URLObject を返します。

URLString には、`http://...` から始まる絶対パスや、Blob URL, 先頭が http や ws から始まらない相対パスを指定できます。また `file://...` から始まるローカルパスも指定できます。

```js
URI.parse("http://example.com/dir/file.ext?query=value#hash")
> {
>   "href":       "http://example.com/dir/file.ext?query=value#hash",
>   "prefix":     "",
>   "protocol":   "http:",
>   "hostname":   "example.com",
>   "port":       "80",
>   "pathname":   "/dir/file.ext",
>   "search":     "?query=value",
>   "hash":       "#hash",
>   "origin":     "http://example.com:80",
>   "host":       "example.com:80",
>   "username":   "",
>   "password":   "",
>   "params":     new URISearchParams("query=value"),
>   "scheme":     "http:",
>   "path":       "/dir/file.ext?query=value#hash",
>   "dir":        "/dir",
>   "file":       "file.ext",
>   "fragment":   "#hash"
> }
```

```js
URI.parse("blob:http://example.com/dir/file.ext?query=value#hash")
> {
>   "href":       "blob:http://example.com/dir/file.ext?query=value#hash",
>   "prefix":     "blob:",
>   "protocol":   "http:",
>   "hostname":   "example.com",
>   "port":       "80",
>   "pathname":   "/dir/file.ext",
>   "search":     "?query=value",
>   "hash":       "#hash",
>   "origin":     "http://example.com:80",
>   "host":       "example.com:80",
>   "username":   "",
>   "password":   "",
>   "params":     new URISearchParams("query=value"),
>   "scheme":     "http:",
>   "path":       "/dir/file.ext?query=value#hash",
>   "dir":        "/dir",
>   "file":       "file.ext",
>   "fragment":   "#hash"
> }
```

```js
URI.parse("./dir/file.ext?a=b#hash")
> {
>   "href":       "./dir/file.ext?a=b#hash",
>   "prefix":     "",
>   "protocol":   "",
>   "hostname":   "",
>   "port":       "",
>   "pathname":   "./dir/file.ext",
>   "search":     "?a=b",
>   "hash":       "#hash",
>   "origin":     "",
>   "host":       "",
>   "username":   "",
>   "password":   "",
>   "params":     new URISearchParams("a=b"),
>   "scheme":     "",
>   "path":       "./dir/file.ext?a=b#hash",
>   "dir":        "./dir",
>   "file":       "file.ext",
>   "fragment":   "#hash"
> }
```

```js
URI.parse("file:///dir/file.ext?a=b#hash")
> {
>   "href":       "file:///dir/file.ext?a=b#hash",
>   "prefix":     "",
>   "protocol":   "file:",
>   "hostname":   "",
>   "port":       "",
>   "pathname":   "/dir/file.ext",
>   "search":     "?a=b",
>   "hash":       "#hash",
>   "origin":     "file://",
>   "host":       "",
>   "username":   "",
>   "password":   "",
>   "params":     new URISearchParams("a=b"),
>   "scheme":     "file:",
>   "path":       "/dir/file.ext?a=b#hash",
>   "dir":        "/dir",
>   "file":       "file.ext",
>   "fragment":   "#hash"
> }
```

```js
URI.parse("file://localhost/dir/file.ext?a=b#hash")
> {
>   "href":       "file://localhost/dir/file.ext?a=b#hash",
>   "prefix":     "",
>   "protocol":   "file:",
>   "hostname":   "",
>   "port":       "",
>   "pathname":   "/dir/file.ext",
>   "search":     "?a=b",
>   "hash":       "#hash",
>   "origin":     "file://",
>   "host":       "",
>   "username":   "",
>   "password":   "",
>   "params":     new URISearchParams("a=b"),
>   "scheme":     "file:",
>   "path":       "/dir/file.ext?a=b#hash",
>   "dir":        "/dir",
>   "file":       "file.ext",
>   "fragment":   "#hash"
> }
```

```js
URI.parse("a.out")
> {
>   "href":       "a.out",
>   "prefix":     "",
>   "protocol":   "",
>   "hostname":   "",
>   "port":       "",
>   "pathname":   "a.out",
>   "search":     "",
>   "hash":       "",
>   "origin":     "",
>   "host":       "",
>   "username":   "",
>   "password":   "",
>   "params":     new URISearchParams(""),
>   "scheme":     "",
>   "path":       "a.out",
>   "dir":        "",
>   "file":       "a.out",
>   "fragment":   ""
> }
```

## URI.isValid

URI.isValid(**url**:URLString|URLStringArray, **canonical**:Boolean = false):Boolean は、**url** が valid なら true を返します。


```js
URI.isValid("http://user:pass@example.com:8080/dir1/dir2/file.ext?a=b;c=d#hash") // -> true
URI.isValid("blob:http://user:pass@example.com:8080/dir1/dir2/file.ext?a=b;c=d#hash") // -> true
```

## URI.build

URI.build(**obj**:URLObject):URLString は、 [URI.parse](#wmurlparse) が生成する URLObject の
prefix, protocol, username, password, hostname, port, pathname, search, hash の各プロパテイの情報を元に、URL文字列を生成します。

```js
URI.build(URI.parse("http://user:pass@example.com:8080/dir1/dir2/file.ext?a=b;c=d#hash"))
> "http://user:pass@example.com:8080/dir1/dir2/file.ext?a=b;c=d#hash"

URI.build(URI.parse("blob:http://user:pass@example.com:8080/dir1/dir2/file.ext?a=b;c=d#hash"))
> "blob:http://user:pass@example.com:8080/dir1/dir2/file.ext?a=b;c=d#hash"
```

## URI.match

URI.match(**pattern**:URLString|PatternURLString, **target**:URLString):Boolean は **pattern** に **target** がマッチする場合に true を返します。

**pattern** の一部にはワイルドカード(`*`, `**`)を埋め込むことができます。

- `*` は1文字以上の任意の長さの文字列(`[-\w.%()]+`)とマッチします。  
    ディレクトリ名やファイル名の一部が不明な場合にもマッチさせる事ができます。
- `**` は1文字以上の任意の長さの文字列(`[-\w.%()/]+`)とマッチします。  
    連続するディレクトリ階層が存在し、途中のディレクトリ階層が不明な場合にもマッチさせる事ができます。

```js

// ワイルドカードを使わない比較
URI.match("http://example.com/dir1/a.png",
          "http://example.com/dir1/a.png"); // -> true


// dir2以下のpngファイルにマッチする
URI.match("http://example.com/dir2/*.png",
          "http://example.com/dir2/a.png"); // -> true


// 全ての png ファイルにマッチする
URI.match("http://example.com/**/*.png",
          "http://example.com/dir1/dir2/file.png"); // -> true


// dir3 以下の全てのファイルにマッチする
URI.match("http://example.com/dir3/**/*",
          "http://example.com/dir3/a/b/c/d"); // -> true
URI.match("http://example.com/dir3/**/*",
          "http://example.com/dir3/a/b/c/d.png"); // -> true


// 全てのディレクトリ、全てのファイルにマッチする
URI.match("http://example.com/**",
          "http://example.com/dir3/a1/b1/c1/d1.png") // -> true


// dir で始まり b1 ディレクトリを含む全てのファイルにマッチする
URI.match("http://example.com/dir*/**/b1/**/*",
          "http://example.com/dir3/a1/b1/c1/d1.png"); // -> true
URI.match("http://example.com/dir*/**/b1/**/*",
          "http://example.com/dir3/a1/xx/b1/zz/c1/d1.png") // -> true

// スキームを持たない相対パスの比較もできます
URI.match("/**", "/dir3/a1/b1/c1/d1.png"); // -> true
URI.match("**/*.png", "dir3/a1/b1/c1/d1.png"); // -> true
URI.match("**/*.gif", "dir3/a1/b1/c1/d1.png"); // -> false
```

## URI.getDir

URI.getDir(**url**:URLString|URLObject):URLString は、pathname からディレクトリを返します。

**url** は絶対パスでも相対パスでも受け付けます。


```js
URI.getDir("http://example.com/a/b/c.ext")      // -> "/a/b/"
URI.getDir("blob:http://example.com/a/b/c.ext") // -> "/a/b/"
```

## URI.getExt

URI.getExt(**url**:URLString|URLObject):URLString は、pathname からファイルの拡張子を返します。

**url** は絶対パスでも相対パスでも受け付けます。


```js
URI.getExt("http://example.com/a/b/c.ext")      // -> "ext"
URI.getExt("http://example.com/a/b/c.ext?a=1")  // -> "ext"
URI.getExt("blob:http://example.com/a/b/c.ext") // -> "ext"
```

## URI.getFileExt

URI.getFileExt(**url**:URLString|URLObject):URLString は、pathname からファイル名と拡張子を返します。

**url** は絶対パスでも相対パスでも受け付けます。


```js
URI.getFileExt("http://example.com/a/b/c.ext")      // -> "c.ext"
URI.getFileExt("http://example.com/a/b/c.ext?a=1")  // -> "c.ext"
URI.getFileExt("blob:http://example.com/a/b/c.ext") // -> "c.ext"
```

## URI.resolve

URI.resolve(**url**:URLString, **basePath**:URLString = ""):URLString は、相対 URL から絶対 URL を生成します。

**url** が絶対パスならそのまま返します。

**url** が相対パスの場合は以下の3通りの結果になります

1. **basePath** が与えられている場合は、**basePath** + **url** として相対パスを絶対パスに変換します。
2. **basePath** が省略されており、ブラウザで実行している場合は、開いているページ + **url** として相対パスを絶対パスに変換します
3. それ以外の場合は **url** をそのまま返します。

```js
URI.resolve("../a/index.html"); // http://example.com/b/index.html で実行すると、
                                // http://example.com/a/index.html が返ります。
```

## URI.normalize
URI.normalize(**url**:String):URLString は、ある程度の **url** の表記のブレを吸収し、正規化した形の URL を返します。

- トリプルドット(...) は無視します
- ダブルスラッシュやトリプルスラッシュはシングルスラッシュ(/) に変換します
- **url** に URL として不正なフォーマットや、URI.normalize が理解できないフォーマットを指定した場合は、**url** をそのまま返します。

```js
URI.normalize("dir/dir2///.//.../a.file") -> "dir/dir2/a.file"
URI.normalize("dir/.../a.file") -> "dir/a.file"
URI.normalize("../../../../a.file") -> "/a.file"
URI.normalize("http://example.com/../../../../a.file") -> "http://example.com/a.file"
URI.normalize("http://example.com/././//./.../a.file") -> "http://example.com/a.file"
URI.normalize("blob:http://example.com/././//./.../a.file") -> "blob:http://example.com/a.file"
```

## URI.isBlob

URI.isBlob(**url**:BlobURLString):Boolean は、**url** が [BlobURL](https://w3c.github.io/FileAPI/#DefinitionOfScheme) の場合に true を返します。

```js
URI.isBlob("https://example.org/9115d58c-bcda-ff47-86e5-083e9a215304#hello")      // -> false
URI.isBlob("blob:https://example.org/9115d58c-bcda-ff47-86e5-083e9a215304#hello") // -> true
```


## URI.getBaseURL

URI.getBaseURL(**url**:URLString|URLObject):URLString は、 url を分解し URIObject.origin + URIObject.dir + "/" を返します。

```js
URI.getBaseURL("http://example.com:8080/a/b/c.ext") // -> "http://example.com:8080/a/b/"
URI.getBaseURL("blob:http://example.com/a/b/c.ext") // -> "blob:http://example.com/a/b/"
```

## URI.isAbsolute
URI.isAbsolute(**url**:URLString):Boolean は、**url** が https, ws, blob, file などのスキーム文字列から始まる 絶対 URL なら true を返します。  

```js
URI.isAbsolute("http://example.com/dir/file.ext?query=value#hash")      // -> true
URI.isAbsolute("blob:http://example.com/dir/file.ext?query=value#hash") // -> true
URI.isAbsolute("./dir/file.ext?a=b#hash")                               // -> false
URI.isAbsolute("file:///dir/file.ext?a=b#hash")                         // -> true
URI.isAbsolute("file://localhost/dir/file.ext?a=b#hash")                // -> true
```

## URI.isRelative
URI.isRelative(**url**:URLString):Boolean は、**url** が https や ws などのスキーム文字列を持たない 相対パス(相対URL) なら true を返します。  
パスが不正な場合は false になります。

## URI.buildQuery

URI.buildQuery(**queryObject**:URLQueryObject, **joint**:String = "&"):URLQueryString は、**queryObject** を **joint** で結合した QueryString を返します。

## URI.parseQuery

URI.parseQuery(**queryString**:URLString|URLQueryString):URLQueryObject は、URLString または QueryString を受け取り、QueryString 部分を分解した URLQueryObject を返します。 

QueryString に同一のキーが存在する場合は、`{ key: [value, ...] }` の配列にまとめます。
以下の例では、`key=value` と `key=value2` は `{ "key": ["value", "value2"] }` になります。

```js
var queryObject = URI.parseQuery(URI.parse("http://example.com/dir/file.exe?key=value&key=value2#hash").search);

console.log(JSON.stringify(queryObject)); // { "key": ["value", "value2"] } 

URI.buildQuery(queryObject) // "key=value&key=value2"
```

## URI.getProtocol

URI.getProtocol(**url**:URLString):ProtocolString は、**url** から protocol 部分を取り出し返します。

"blob:http://..." といった Blob URL の場合は "http:" を返します。

```js
URI.getProtocol("https://example.org/9115d58c-bcda-ff47-86e5-083e9a215304#hello"); // -> "https:"
URI.getProtocol("blob:https://example.org/9115d58c-bcda-ff47-86e5-083e9a215304#hello"); // -> "https:"
URI.getProtocol("wss://example.org/9115d58c-bcda-ff47-86e5-083e9a215304#hello"); // -> "wss:"
```

## URI.addCacheBustingKeyword
URI.addCacheBustingKeyword(**url**:URLString, **keyword**:ASCIIString = "t"):URLString は、URLをユニークにするための**keyword** を **queryString** に追加します。

keyword に指定できる文字種は、A-Z, a-z, _ です。


## URI.encode
URI.encode(**source**:String):String は encodeURIComponent の polyfill です。

encodeURIComponent が利用できない環境用です。

## URI.decode
URI.decode(**source**:String):String は decodeURIComponent の polyfill です。

decodeURIComponent が利用できない環境用です。

