URI.js は、URLとパスに関する機能を提供します。

-----

URI.js の提供する機能自体は、それほど珍しいものではありません。  
よく知られているものとしては、ブラウザの window.location や window.URL, Node.js の [url module](https://nodejs.org/api/url.html) などがあります。

URI.js は各環境毎に存在するAPIの違いを吸収し、全ての環境で統一された機能を提供します。

# ネイティブAPIとURI.jsの違い

各環境に存在するネイティブAPIと、URI.jsの違いを見てみましょう。

## window.location

ブラウザに古くから存在する window.location.href に URL を代入すると URL を分解することができます。  
hidden 状態の iframe などを媒介に利用可能なのですが、これだけのためにわざわざ iframe を作成するのも面倒です。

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
location.href によるURLパースと同様の結果を得ることができます。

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

Node.js の [url モジュール](https://nodejs.org/api/url.html)も URI.js と同様の機能を持っています。

url モジュールの返す結果には origin, username, password プロパティが存在せず、代わりに query, path, auth, slashes プロパティが存在するなど、window.URL の結果とはかなり違いがあります。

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

URI.js の URI.parse の結果を利用する場合は、環境の違いを意識する必要はなくなります。  
[URLObject](./URLObject) も参照してください。

```js
var urlObject = WebModule.URI.parse("http://user:pass@example.com:8080/dir1/dir2/file.ext?a=b;c=d#hash");
urlObject = {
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
    // --- extras properties ---
    scheme:     "http:",
    path:       "/dir1/dir2/file.ext?a=b;c=d",
    dir:        "/dir1/dir2/",                // [!] has last slash
    file:       "file.ext",
    fragment:   "#fragment"
};
```


## まとめ

各APIが返す Object の properties をまとめるとこのようになります。

| property  | window.location | window.URL()    | require("url").parse()     | URI.js<br>URI.parse()     |
|-----------|---------------|---------------|---------------|---------------|
| href      | YES           | YES           | YES           | YES           |
| protocol  | YES           | YES           | YES           | YES           |
| origin    | YES           | YES           |               | YES           |
| host      | YES           | YES           | YES           | YES           |
| hostname  | YES           | YES           | YES           | YES           |
| port:     | YES           | YES           | YES           | YES           |
| username  | YES           | YES           |               | YES           |
| password  | YES           | YES           |               | YES           |
| pathname  | YES           | YES           | YES           | YES           |
| search    | YES           | YES           | YES           | YES           |
| hash      | YES           | YES           | YES           | YES           |
| query     |               |               | YES           | YES           |
| path      |               |               | YES           | YES           |
| auth      |               |               | YES           |               |
| slashes   |               |               | YES           |               |
| scheme    |               |               |               | YES           |
| dir       |               |               |               | YES           |
| file      |               |               |               | YES           |
| fragment  |               |               |               | YES           |


