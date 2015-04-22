URI.js は、URLとパスに関する機能を提供します

- [URLをバラバラに分解](./URI#uriparse)し、[バラバラになった情報からURLを復元](#uribuild)する
- [相対URLを解決し](./URI#uriresolve)、絶対URLに変換する
- [一部が破損しているパスの正規化](./URI#urinormalize)を行う
- [絶対URLの判別](./URI#uriisabsolute)と[相対URLの判別](./URI#uriisrelative)を行う
- [QueryStringの分解](./URI#uriparsequery)と、[バラバラになった情報からQueryStringを復元](./URI#uribuildquery)する
- encodeURIComponent と decodeURIComponent の polyfill 実装の提供
