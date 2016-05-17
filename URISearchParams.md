## Namespace

Entity of URISearchParams module is located in the global.WebModule.URISearchParams.  
If you want [publish to global namespace](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global).

> URISearchParams モジュールの実体は、global.WebModule.URISearchParams にあります。  
> [global 名前空間に直接公開](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global)する事もできます。その場合は global.URISearchParams でもアクセス可能になります。


## API

URISearchParams は [window.URLSearchParams](https://developer.mozilla.org/en-US/docs/Web/API/URLSearchParams) の polyfill 実装です。

URLSearchParams と同じ API を URLSearchParams を使えない環境や Node.js でも利用可能になります。


```js
var source = new URISearchParams("key=value&a=b&a=1");

source.toString() // -> "key=value&a=b&a=1",
source.append("b", 2);
source.toString() // -> "key=value&a=b&a=1&b=2"
```
