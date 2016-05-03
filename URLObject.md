
URLObject は、 [URI()](./URI#uri) や [URI.parse](./URI#uriparse) が返す URLString を分解した結果を格納した Object です。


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
    scheme:     "http:",
    path:       "/dir1/dir2/file.ext?a=b;c=d",
    dir:        "/dir1/dir2/",                // [!] has last slash
    file:       "file.ext",
    fragment:   "#fragment"
};
```

URLObject の各プロパティの意味と実際の値を整理するとこのようになります。

| property      | value                 |             |
|---------------|-----------------------|-------------|
| href          | "http://...#fragment" | 分解前のURLです |
| prefix        | ""                    | Blob URL の場合に "blob:" が格納されます |
| protocol      | "http:"               | プロトコルです。<br /> `"http:", "https:", "ws:", "wss:"` または 空文字列になります |
| origin        | "http://example.com:8080" | プロトコル + ホスト名 + ポート番号です |
| host          | "example.com:8080"    | ホスト名 + ポート番号です |
| hostname      | "example.com"         | ホスト名です |
| port          | "8080"                | ポート番号です。<br />ポート番号が不明な場合は空になります |
| secure        | false                 | https か wss で true になります |
| auth          | "user:pass"           | username + ":" + password です |
| username      | "user"                | Basic認証用のユーザ名です |
| password      | "pass"                | Basic認証用のパスワードです |
| pathname      | "/dir1/dir2/file.ext" | パス情報です |
| search        | "?a=b;c=d"            | QueryString です |
| hash          | "#fragment"           | hash 情報です。先頭に # が付きます |
| ============= | ===================== | =================== |
| scheme        | "http:"               | protocol の alias です |
| path          | "/dir1/dir2/file.ext?a=b;c=d#fragment" | pathname + search + fragment です |
| dir           | "/dir1/dir2/"         | ディレクトリパス情報です。<br />先頭はドットやスラッシュで始まる場合があります。<br />パスの末尾は "/" で終わります |
| file          | "file.ext"            | ファイル情報です |
| fragment      | "#fragment"           | hash の alias です |

scheme, path, dir, file, fragment は extras properties です。  
URLの構成要素としては必須ではありませんが、あると便利な property として重宝します。



