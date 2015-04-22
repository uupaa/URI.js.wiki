URLObject は、 [URI.parse](./URI#uriparse) が返す URLString を分解した結果を格納した Object です。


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

上記の、URLObject に格納されている情報を整理するとこのようになります。

| key | value | note        |
|---------------|-----------------------|-------------|
| href          | "http://...#fragment" | URI.parse の引数(url)のコピーです |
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
