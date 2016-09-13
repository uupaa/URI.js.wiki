URI.js は、URLとパスに関する機能を提供します。

-----

URI.js の提供する機能自体は、それほど珍しいものではありません。  
よく知られているものとしては、ブラウザの window.location や window.URL, Node.js の [url module](https://nodejs.org/api/url.html) などがあります。

URI.js は各環境毎に存在するAPIの違いを吸収し、全ての環境で統一された機能を提供します。

# ネイティブAPIとURI.jsの違い

各環境に存在するネイティブAPIと、URI.jsの違いを見てみましょう。

## window.location

ブラウザに古くから存在する window.location.href に URL を代入すると URL を分解することができます。  
hidden 状態の iframe などを媒介にすることで、URLを分解することも可能なのですが、これだけのためにわざわざ iframe を作成するのもかなり面倒なため、この振る舞いはほとんど活用されていません。またCORS問題もあるため、この手法は既に過去の物となっています。

```js
location.href = "http://user:pass@example.com:8080/dir1/dir2/file.ext?a=b;c=d#hash";
location = {
    href:       "http://user:pass@example.com:8080/dir1/dir2/file.ext?a=b;c=d#hash",
    protocol:   "http:",
    origin:     "http://example.com:8080",
    host:       "example.com:8080",
    hostname:   "example.com",
    port:       "8080",
    username:   "user",
    password:   "pass",
    pathname:   "/dir1/dir2/file.ext",
    search:     "?a=b;c=d",
    hash:       "#hash",
};
```

## window.URL

window.URL(url) を使ったURLの分解は新しい機能で、[まだ利用できないブラウザもあります](http://caniuse.com/#search=URL)。
location.href によるURLの分解と同様の結果を得ることができます。

```js
var result = new window.URL("http://user:pass@example.com:8080/dir1/dir2/file.ext?a=b;c=d#hash");
result = {
    href:       "http://user:pass@example.com:8080/dir1/dir2/file.ext?a=b;c=d#hash",
    protocol:   "http:",
    origin:     "http://example.com:8080",
    host:       "example.com:8080",
    hostname:   "example.com",
    port:       "8080",
    username:   "user"
    password:   "pass",
    pathname:   "/dir1/dir2/file.ext",
    search:     "?a=b;c=d",
    hash:       "#hash"
};
```

## Node::url

Node.js の [url モジュール](https://nodejs.org/api/url.html)を使うとURLを分解することができます。

url モジュールの返す結果には origin, username, password プロパティが存在せず、代わりに query, path, auth, slashes プロパティが存在するなど、 window.URL の実行結果とはかなり違いがあります。

```js
var result = requre("url").parse("http://user:pass@example.com:8080/dir1/dir2/file.ext?a=b;c=d#hash")
result = {
    href:       "http://user:pass@example.com:8080/dir1/dir2/file.ext?a=b;c=d#hash",
    protocol:   "http:",
  //origin:
    host:       "example.com:8080",
    hostname:   "example.com",
    port:       "8080",
  //username:
  //password:
    pathname:   "/dir1/dir2/file.ext",
    search:     "?a=b;c=d",
    hash:       "#hash",
    // --- extras properties ---
    query:      "a=b;c=d",
    path:       "/dir1/dir2/file.ext?a=b;c=d",
    auth:       "user:pass",
    slashes:    true
};
```

## URI.js

URI.js の URI.parse を利用すると、APIの違いや環境の違いを意識する必要はなくなります。  
[URLObject](./URLObject) を参照してください。

```js
var urlObject = URI.parse("http://user:pass@example.com:8080/dir1/dir2/file.ext?a=b;c=d#hash");
urlObject = {
    href:       "http://user:pass@example.com:8080/dir1/dir2/file.ext?a=b;c=d#hash",
    prefix:     "",
    protocol:   "http:",
    origin:     "http://example.com:8080",
    host:       "example.com:8080",
    hostname:   "example.com",
    port:       "8080",
    username:   "user",
    password:   "pass",
    pathname:   "/dir1/dir2/file.ext",
    search:     "?a=b;c=d",
    hash:       "#hash",
    // --- extras properties ---
    params:     new URISearchParams("a=b;c=d"),
    scheme:     "http:",
    path:       "/dir1/dir2/file.ext?a=b;c=d",
    dir:        "/dir1/dir2/",                // [!] has last slash
    file:       "file.ext",
    fragment:   "#fragment"
};
```


## まとめ

各APIが返す Object の properties をまとめるとこのようになります。

| property  | window.location | window.URL() | require("url").parse() | URI.js<br>URI.parse() |
|-----------|---------------|---------------|---------------|---------------|
| href      | :o:           | :o:           | :o:           | :o:          |
| prefix    |               |               |               | :o:          |
| protocol  | :o:           | :o:           | :o:           | :o:          |
| origin    | :o:           | :o:           |               | :o:          |
| host      | :o:           | :o:           | :o:           | :o:          |
| hostname  | :o:           | :o:           | :o:           | :o:          |
| port:     | :o:           | :o:           | :o:           | :o:          |
| username  | :o:           | :o:           |               | :o:          |
| password  | :o:           | :o:           |               | :o:          |
| pathname  | :o:           | :o:           | :o:           | :o:          |
| search    | :o:           | :o:           | :o:           | :o:          |
| params    |               |               |               | :o:          |
| hash      | :o:           | :o:           | :o:           | :o:          |
| query     |               |               | :o:           | :o:          |
| path      |               |               | :o:           | :o:          |
| auth      |               |               | :o:           |              |
| slashes   |               |               | :o:           |              |
| scheme    |               |               |               | :o:          |
| dir       |               |               |               | :o:          |
| file      |               |               |               | :o:          |
| fragment  |               |               |               | :o:          |

QueryString を専門に扱う [URISearchParams](URISearchParams) もあります