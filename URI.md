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
- [URI.getDir](#urigetdir) - URL の pathname からディレクトリ部分を取り出します
- [URI.getExt](#urigetext) - URL の pathname から拡張子部分を取り出します
- [URI.resolve](#uriresolve) - 相対 URL から絶対 URL を生成します
- [URI.normalize](#urinormalize) - URL を正規化します
- [URI.isBlob](#uriisblob) - BlobURL で true を返します
- [URI.isAbsolute](#uriisabsolute) - 絶対 URL なら true を返します
- [URI.isRelative](#uriisrelative) - 相対 URL なら true を返します
- [URI.buildQuery](#uribuildquery) - QueryString を合成します
- [URI.parseQuery](#uriparsequery) - QueryString を分解します
- [URI.addCacheBustingKeyword](#uriaddcachebustingkeyword) - URLをユニークにするためのキーワードをQueryStringに追加します

## URI
URI(**url**:URLString):URLObject は、 [URI.parse](#uriparse)(url) の結果を返します。

```js
URI.parse("http://example.com/dir/file.ext?query=value#hash")
// -> {
//   "href":       "http://example.com/dir/file.ext?query=value#hash",
//   "protocol":   "http:",
//   "hostname":   "example.com",
//   "port":       "80",
//   "pathname":   "/dir/file.ext",
//   "search":     "?query=value",
//   "hash":       "#hash",
//   "origin":     "http://example.com:80",
//   "host":       "example.com:80",
//   "username":   "",
//   "password":   "",
//   "scheme":     "http:",
//   "path":       "/dir/file.ext?query=value#hash",
//   "dir":        "/dir",
//   "file":       "file.ext",
//   "fragment":   "#hash"
// }
```

## URI.parse
URI.parse(**url**:URLString):URLObject は、**url** を分解し、**url** の各要素を格納した URLObject を返します。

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

URI.isValid(**url**:URLString|URLStringArray, **canonical**:Boolean = false):Boolean は、**url** が valid なら true を返します。

**url** が BlobURL の場合は false を返します。

## URI.build

URI.build(**obj**:URLObject):URLString は、 [URI.parse](#wmurlparse) が生成する URLObject の
protocol, username, password, hostname, port, pathname, search, hash の各プロパテイの情報を元に、URL文字列を生成します。

```js
var url    = "http://user:pass@example.com:8080/dir1/dir2/file.ext?a=b;c=d#hash";
var result = URI.build(URI.parse(url));

console.log(url === result); // -> true;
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

URI.getDir(**url**:URLString|URLObject):URLString は、pathname のディレクトリ部分を返します。

**url** は絶対パスでも相対パスでも受け付けます。


```js
var url = "http://example.com/a/b/c.ext"

URI.getDir(url); // -> "/a/b/"
```

## URI.getExt

URI.getExt(**url**:URLString|URLObject):URLString は、pathname の拡張子部分を返します。

**url** は絶対パスでも相対パスでも受け付けます。


```js
var url = "http://example.com/a/b/c.ext"

URI.getExt(url); // -> "ext"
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
    - BlobURL を指定した場合もそのまま返します。

```js
URI.normalize("dir/dir2///.//.../a.file") -> "dir/dir2/a.file"
URI.normalize("dir/.../a.file") -> "dir/a.file"
URI.normalize("../../../../a.file") -> "/a.file"
URI.normalize("http://example.com/../../../../a.file") -> "http://example.com/a.file"
URI.normalize("http://example.com/././//./.../a.file") -> "http://example.com/a.file"
```

## URI.isBlob

URI.isBlob(**url**:BlobURLString):Boolean は、**url** が [BlobURL](https://w3c.github.io/FileAPI/#DefinitionOfScheme) の場合に true を返します。 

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
URI.isAbsolute(**url**:URLString):Boolean は、**url** が https や ws などのスキーム文字列から始まる 絶対 URL なら true を返します。  
URL として不正なフォーマットや BlobURL は false になります。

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

## URI.addCacheBustingKeyword
URI.addCacheBustingKeyword(**url**:URLString, **keyword**:ASCIIString = "t"):URLString は、URLをユニークにするための**keyword** を **queryString** に追加します。

keyword に指定できる文字種は、A-Z, a-z, _ です。


## URI.encode
URI.encode(**source**:String):String は encodeURIComponent の polyfill です。

encodeURIComponent が利用できない環境用です。

## URI.decode
URI.decode(**source**:String):String は decodeURIComponent の polyfill です。

decodeURIComponent が利用できない環境用です。
