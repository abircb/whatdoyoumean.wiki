## WDYM
What do you mean?

**Overview**: Converts [Common Log Format (CLF)](https://en.wikipedia.org/wiki/Common_Log_Format) into more useful JSON and/or CSV.

__Internal implementation__: A custom ([Duplex](https://nodejs.org/api/stream.html#stream_class_stream_duplex)) [Transform](https://nodejs.org/api/stream.html#stream_class_stream_transform) stream.

__Getting Started__:

When you want to convert CLF to CSV:

```js
const wdymCSV = require('wdym').csv
```

When you want to convert CLF to JSON:
```js
const wdymJSON = require('wdym').json
```

## API methods

* __Class__: [WDYM](#class-wdym)
    * [.isCLF(line)](#WDYM+isCLF) ⇒ <code>Array</code>
* __Children__: 
    * [WDYM_CSV](#class-wdym_csv)
        * [toCSV(clf)](#class-wdym_csv+toCSV) ⇒ ``String``
    * [WDYM_JSON](#class-wdym_json)
        * [toJSON(clf)](#class-wdym_json+toJSON) ⇒ ``String``

## Class: WDYM

**Kind**: global class, no constructor — instance method(s) can only be used through its child classes.

**Parent**: This class inherits from [stream.Transform](https://nodejs.org/api/stream.html#stream_class_stream_transform), allowing the objects of its child classes to be used in pipes and similar stream operations.

<a name="WDYM+isCLF"></a>

### wdym.isCLF(line, [options]) ⇒ <code>Array</code>
Matches the provided line to [standardised](https://en.wikipedia.org/wiki/Common_Log_Format) (ASCII) CLF Log format. If in strict mode, returns the full match only after validation of each log's components (such as remote host and HTTP status code).

**Kind**: instance method of [<code>WDYM</code>](#class-wdym)

| Param | Type | Description |
| --- | --- | --- |
| line | <code>String</code> | the string to match |
| [options] | <code>Object</code> |  |
| [options.strict] | <code>Boolean</code> | enables strict mode |

**Return value**: returns an <code>Array</code> whose contents match the [schema](#csv-schema) below (if the line is in CLF) or ``null``.

__Example__:
```js
const wdymCSV = require('wdym').csv
const clf = '127.0.0.1 - g [27/Apr/2012:11:27:36 +0700] "GET /ss.html HTTP/1.1" 200 2326'

const match = wdymCSV.isCLF(clf, { strict: true })
//=> [ 
//  '127.0.0.1 - g [27/Apr/2012:11:27:36 +0700] "GET /ss.html HTTP/1.1" 200 2326',
//  '127.0.0.1',
//  '-',
//  'g',
//  '27/Apr/2012:11:27:36 +0700',
//  'GET /ss.html HTTP/1.1',
//  '200',
//  '2326',
//  ...
// ]
```

## Class: WDYM_CSV

**Kind**: global class

**Parent**: [WDYM](#class-wdym)

<a name="class-wdym_csv+toCSV"></a>

### wdym.toCSV(clf) ⇒ <code>Array</code>

Parses the CLF logs and converts them to CSV.

**Kind**: instance method of [<code>WDYM_CSV</code>](#class-wdym_csv)

| Param | Type | Description |
| --- | --- | --- |
| clf | <code>String</code> | the CLF logs — separated by the newline character |

**Throws**:

- <code>IncorrectFormatError</code> - when one (or more) of the logs is not in CLF
- <code>ValidationError</code> - when one (or more) of the logs' components fail to validate

**Return value**: the logs as a single CSV string.

__Example__:

```js
const wdymCSV = require('wdym').csv
const clf = '127.0.0.1 - g [27/Apr/2012:11:27:36 +0700] "GET /ss.html HTTP/1.1" 200 2326'

const csv = wdymCSV.toCSV(clf)
//=> 
//  REMOTE HOST,REMOTE LOG NAME,USER ID,DATE,REQUEST,HTTP STATUS CODE,SIZE
//  127.0.0.1,-,g,Fri Apr 27 2012 09:57:36 GMT+0530 (India Standard Time),GET /ss.html HTTP/1.1,200,2326
```

## Class: WDYM_JSON

**Kind**: global class

**Parent**: [WDYM](#class-wdym)

<a name="class-wdym_json+toJSON"></a>

### wdym.toJSON(clf) ⇒ <code>Array</code>

Parses the CLF logs and converts them to JSON.

**Kind**: instance method of [<code>WDYM_JSON</code>](#class-wdym_json)

| Param | Type | Description |
| --- | --- | --- |
| clf | <code>String</code> | the CLF logs — separated by the newline character |

**Throws**:

- <code>IncorrectFormatError</code> - when one (or more) of the logs is not in CLF
- <code>ValidationError</code> - when one (or more) of the logs' components fail to validate

**Return value**: the logs as a single JSON object that corresponds to the schema in the example below

__Example__:

```js
const wdymJSON = require('wdym').json
const clf = '127.0.0.1 - g [27/Apr/2012:11:27:36 +0700] "GET /ss.html HTTP/1.1" 200 2326'

const json = wdymJSON.toJSON(clf)
//=> {
//  "log": [
//    {
//      "remoteHost": "127.0.0.1",
//      "remoteLogName": "-",
//      "authUser": "g",
//      "date": "2012-04-27T04:27:36.000Z",
//      "request": "GET /ss.html HTTP/1.1",
//      "status": 200,
//      "size": 2326
//    }
//  ]
// }
```

## Notes
<a name="csv-schema"></a>
__more on__ [.isCLF(line)](#WDYM+isCLF) __return value__: 

[  `0`: input,

  `1`: remote host/IP Address of the client,

  `2`: [RFC 1413](https://tools.ietf.org/html/rfc1413) identity of the client,

  `3`: user ID,

  `4`: date,

  `5`: request,

  `6`: HTTP status code,

  `7`: size of the object returned to the client (in bytes),
  
  `...`: miscellaneous ] 