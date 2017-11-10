```js
const REGEXP_URL =
  /^([\w\+\-\.]+:)\/\/(?:(?:([\w:]+)@)?([^\/:]+)(?::(\d*))?)([^ ?#]*)(?:(\?[^#]*))?(?:(#.*))?$/;
//  ~~~~~~~~~~~~~~       ~~~~~~~~~~~~~ ~~~~~~~~~    ~~~~~   ~~~~~~~~~   ~~~~~~~~~     ~~~~~
//  https://             user:pass@    host.name    :port   /dir/f.ext  ?key=value    #hash
//  [1]                  [2]           [3]          [4]     [5]         [6]           [7]

const REGEXP_BLOB =
  /^blob:([\w\+\-\.]+:)\/\/(?:([^\/:]+)(?::(\d*))?)\/([-0-9A-F]+)(?:(#.*))?$/;
//       ~~~~~~~~~~~~~~       ~~~~~~~~~    ~~~~~     ~~~~~~~~~~~~   ~~~~~
//       https://             host.name    :port     UUID           #hash
//       [1]                  [2]          [3]       [4]            [5]

const REGEXP_FILE =
  /^file:\/\/(localhost)?([^ ?#]*)(?:(\?[^#]*))?(?:(#.*))?$/i;
//           ~~~~~~~~~~~ ~~~~~~~~~   ~~~~~~~~~     ~~~~~
//            localhost  /dir/f.ext  ?key=value    #hash
//            [1]        [2]         [3]           [4]

const REGEXP_PATH =
  /^([^ ?#]*)(?:(\?[^#]*))?(?:(#.*))?$/;
//  ~~~~~~~~~   ~~~~~~~~~     ~~~~~
//  /dir/f.ext  ?key=value    #hash
//  [1]         [2]           [3]
```

## Path pattern

```js
  // spec: http://tools.ietf.org/html/rfc3986#section-3.3
  //
  //    path          = path-abempty / path-absolute
  //    path-abempty  = *( "/" segment )
  //    path-absolute = "/" [ segment-nz *( "/" segment ) ]
  //    segment       = *pchar
  //    segment-nz    = 1*pchar
  //    pchar         = unreserved / pct-encoded / sub-delims / ":" / "@"
  //    unreserved    = ALPHA / DIGIT / "-" / "." / "_" / "~"
  //    pct-encoded   = "%" HEXDIG HEXDIG
  //    sub-delims    = "!" / "$" / "&" / "'" / "(" / ")" / "*" / "+" / "," / ";" / "="
```

## Scheme pattern

```js
  // spec: http://tools.ietf.org/html/rfc3986#section-3.1
  //
  //    scheme = ALPHA *( ALPHA / DIGIT / "+" / "-" / "." )
```