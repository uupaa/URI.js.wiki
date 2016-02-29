## Namespace

URI オブジェクトは、WebModule 名前空間以下に配置(`WebModule.URI`)されています。  

URI.js を読み込む前に [`WebModule.publish = true;`](https://github.com/uupaa/WebModule/wiki/WebModule.js) を行うと、
URI オブジェクトを [GLOBAL 名前空間以下に直接配置](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global) できます。



## API 

```js
function URI(url) { // @ret URLString
                    // @ret URLObject - URI.parse(urlString) result
    return URI.parse(url);
}

URI["isValid"]    = URI_isValid;      // URI.isValid(url:URLString|URLStringArray, canonical:Boolean = false):Boolean
URI["parse"]      = URI_parse;        // URI.parse(url:URLString):URLObject
URI["build"]      = URI_build;        // URI.build(obj:URLObject):URLString
URI["match"]      = URI_match;        // URI.match(pattern:URLString|PatternURLString, target:URLString):Boolean
URI["getDir"]     = URI_getDir;       // URI.getDir(url:URLString|URLObject):URLString
URI["resolve"]    = URI_resolve;      // URI.resolve(url:URLString, basePath:URLString = ""):URLString
URI["normalize"]  = URI_normalize;    // URI.normalize(url:URLString):URLString
URI["isBlob"]     = URI_isBlob;       // URI.isBlob(url:URLString|BlobURLString):Boolean
URI["isAbsolute"] = URI_isAbsolute;   // URI.isAbsolute(url:URLString):Boolean
URI["isRelative"] = URI_isRelative;   // URI.isRelative(url:URLString):Boolean
URI["buildQuery"] = URI_buildQuery;   // URI.buildQuery(url:URLQueryObject, joint:String = "&"):URLQueryString
URI["parseQuery"] = URI_parseQuery;   // URI.parseQuery(queryString:URLString/URLQueryString):URLQueryObject
URI["addCacheBustingKeyword"] = URI_addCacheBustingKeyword; // URI.addCacheBustingKeyword(url:URLString, keyword:String = "t"):URLString
```

## URI
URI(url:URLString):URLObject は、 [URI.parse](#uriparse)(url) の結果を返します。


## URI.parse
URI.parse(url:URLString):URLObject は、url を分解し、url の各要素を格納した URLObject を返します。

URLString には、`http://...` から始まる絶対パスや、先頭が http や ws から始まらない相対パスを指定できます。また `file://...` から始まるローカルパスも指定できます。

```js
console.log( JSON.stringify( URI.parse("http://example.com/dir/file.ext?query=value#hash"), null, 2) );
{
  "href":       "http://example.com/dir/file.ext?query=value#hash",
  "protocol":   "http:",
  "hostname":   "example.com",
  "port":       "80",
  "pathname":   "/dir/file.ext",
  "search":     "?query=value",
  "hash":       "#hash",
  "origin":     "http://example.com:80",
  "host":       "example.com:80",
  "username":   "",
  "password":   "",
  "scheme":     "http:",
  "path":       "/dir/file.ext?query=value#hash",
  "dir":        "/dir",
  "file":       "file.ext",
  "fragment":   "#hash"
}
```

```js
console.log( JSON.stringify( URI.parse("./dir/file.ext?a=b#hash"), null, 2) );
{
  "href":       "./dir/file.ext?a=b#hash",
  "protocol":   "",
  "hostname":   "",
  "port":       "",
  "pathname":   "./dir/file.ext",
  "search":     "?a=b",
  "hash":       "#hash",
  "origin":     "",
  "host":       "",
  "username":   "",
  "password":   "",
  "scheme":     "",
  "path":       "./dir/file.ext?a=b#hash",
  "dir":        "./dir",
  "file":       "file.ext",
  "fragment":   "#hash"
}
```

```js
console.log( JSON.stringify( URI.parse("file:///dir/file.ext?a=b#hash"), null, 2) ); // equality
console.log( JSON.stringify( URI.parse("file://localhost/dir/file.ext?a=b#hash"), null, 2) );
{
  "href":       "file:///dir/file.ext?a=b#hash" or "file://localhost/dir/file.ext?a=b#hash",
  "protocol":   "file:",
  "hostname":   "",
  "port":       "",
  "pathname":   "/dir/file.ext",
  "search":     "?a=b",
  "hash":       "#hash",
  "origin":     "file://",
  "host":       "",
  "username":   "",
  "password":   "",
  "scheme":     "file:",
  "path":       "/dir/file.ext?a=b#hash",
  "dir":        "/dir",
  "file":       "file.ext",
  "fragment":   "#hash"
}
```

```js
console.log( JSON.stringify( URI.parse("a.out"), null, 2) );
{
  "href":       "a.out",
  "protocol":   "",
  "hostname":   "",
  "port":       "",
  "pathname":   "a.out",
  "search":     "",
  "hash":       "",
  "origin":     "",
  "host":       "",
  "username":   "",
  "password":   "",
  "scheme":     "",
  "path":       "a.out",
  "dir":        "",
  "file":       "a.out",
  "fragment":   ""
}
```

## URI.isValid

URI.isValid(url:URLString|URLStringArray, canonical:Boolean = false):Boolean は、url が valid なら true を返します。
 
url が BlobURL の場合は false を返します。

## URI.build

URI.build(obj:URLObject):URLString は、 [URI.parse](#wmurlparse) が生成する URLObject の
protocol, username, password, hostname, port, pathname, search, hash の各プロパテイの情報を元に、URL文字列を生成します。

```js
var url    = "http://user:pass@example.com:8080/dir1/dir2/file.ext?a=b;c=d#hash";
var result = URI.build(URI.parse(url));

console.log(url === result); // -> true;
```

## URI.match

URI.match(pattern:URLString|PatternURLString, target:URLString):Boolean は pattern に target がマッチする場合に true を返します。

pattern の一部にはワイルドカード(`*`, `**`)を埋め込むことができます。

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

URI.getDir(**url**:URLString|URLObject):URLString は、pathname 部分からファイルパスを除去した pathname を返します。

**url** は絶対パスでも相対パスでも受け付けます。


```js
var url = "http://example.com/a/b/c.ext"

URI.getDur(url); // -> "/a/b/",  "c.ext" の部分が trim されました
```

## URI.resolve

URI.resolve(url:URLString, basePath:URLString = ""):URLString は、相対 URL から絶対 URL を生成します。

url が絶対パスならそのまま返します。

url が相対パスの場合は以下の3通りの結果になります

1. basePath が与えられている場合は、basePath + url として相対パスを絶対パスに変換します。
2. basePath が省略されており、ブラウザで実行している場合は、開いているページ + url として相対パスを絶対パスに変換します
3. それ以外の場合は url をそのまま返します。

```js
URI.resolve("../a/index.html"); // http://example.com/b/index.html で実行すると、
                                // http://example.com/a/index.html が返ります。
```

## URI.normalize
URI.normalize(url:String):URLString は、ある程度の url の表記のブレを吸収し、正規化した形の URL を返します。

- トリプルドット(...) は無視します
- ダブルスラッシュやトリプルスラッシュはシングルスラッシュ(/) に変換します
- url に URL として不正なフォーマットや、URI.normalize が理解できないフォーマットを指定した場合は、url をそのまま返します。
    - BlobURL を指定した場合もそのまま返します。

```js
URI.normalize("dir/dir2///.//.../a.file") -> "dir/dir2/a.file"
URI.normalize("dir/.../a.file") -> "dir/a.file"
URI.normalize("../../../../a.file") -> "/a.file"
URI.normalize("http://example.com/../../../../a.file") -> "http://example.com/a.file"
URI.normalize("http://example.com/././//./.../a.file") -> "http://example.com/a.file"
```

## URI.isBlob

URI.isBlob(url:BlobURLString):Boolean は、url が [BlobURL](https://w3c.github.io/FileAPI/#DefinitionOfScheme) の場合に true を返します。 

```js
URI.isBlob("blob:https://example.org/9115d58c-bcda-ff47-86e5-083e9a215304#hello"); // -> true
```

BlobURL は特殊な形式の URL です。URLを扱う URI.parse や URI.isAbsolute といった関数はそのままでは BlobURL を不正な URL と見なすため、先頭5byte(blob:)を削除してから処理する必要があるでしょう。

```js
function parseURL(url) { // @arg URLString|BlobURLString
                         // @ret URLObject
    if (URI.isBlob(url)) {
        url = url.slice(5); // trim "blob/"
    }
    return URI.parse(url);
}
```

## URI.isAbsolute
URI.isAbsolute(url:URLString):Boolean は、url が https や ws などのスキーム文字列から始まる 絶対 URL なら true を返します。  
URL として不正なフォーマットや BlobURL は false になります。

## URI.isRelative
URI.isRelative(url:URLString):Boolean は、url が https や ws などのスキーム文字列を持たない 相対パス(相対URL) なら true を返します。  
パスが不正な場合は false になります。

## URI.buildQuery

URI.buildQuery(queryObject:URLQueryObject, joint:String = "&"):URLQueryString は、queryObject を joint で結合した QueryString を返します。

## URI.parseQuery

URI.parseQuery(queryString:URLString|URLQueryString):URLQueryObject は、URLString または QueryString を受け取り、QueryString 部分を分解した URLQueryObject を返します。 

QueryString に同一のキーが存在する場合は、`{ key: [value, ...] }` の配列にまとめます。
以下の例では、`key=value` と `key=value2` は `{ "key": ["value", "value2"] }` になります。

```js
var queryObject = URI.parseQuery(URI.parse("http://example.com/dir/file.exe?key=value&key=value2#hash").search);

console.log(JSON.stringify(queryObject)); // { "key": ["value", "value2"] } 

URI.buildQuery(queryObject) // "key=value&key=value2"
```

## URI.addCacheBustingKeyword
URI.addCacheBustingKeyword(url:URLString, keyword:ASCIIString = "t"):URLString は、URLをユニークにするためのkeyword を queryString に追加します。

keyword に指定できる文字種は、A-Z, a-z, _ です。


## URI.encode
URI.encode(source:String):String は encodeURIComponent の polyfill です。

encodeURIComponent が利用できない環境用です。

## URI.decode
URI.decode(source:String):String は decodeURIComponent の polyfill です。

decodeURIComponent が利用できない環境用です。
