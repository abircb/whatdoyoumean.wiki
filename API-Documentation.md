<a name="WDYM"></a>

## WDYM
What do you mean?

**Overview**: Converts [Common Log Format (CLF)](https://en.wikipedia.org/wiki/Common_Log_Format) into more useful JSON.

__Internal implementation__: A custom ([Duplex](https://nodejs.org/api/stream.html#stream_class_stream_duplex)) [Transform](https://nodejs.org/api/stream.html#stream_class_stream_transform) stream.

* [WDYM](#WDYM)
    * [._transform(chunk, encoding, callback)](#WDYM+_transform)
    * [.isCLF(line)](#WDYM+isCLF) ⇒ <code>Array</code>

**Kind**: global class

**Parent**: [stream.Transform](https://nodejs.org/api/stream.html#stream_class_stream_transform)

<a name="WDYM+_transform"></a>

### wdym.\_transform(chunk, encoding, callback)
Transforms input stream in Common Log Format into useful JSON.

**Kind**: instance method of [<code>WDYM</code>](#WDYM)

| Param | Type | Description |
| --- | --- | --- |
| chunk | <code>stream.Readable</code> | the input stream of data |
| encoding | <code>String</code> | character encoding of the chunk |
| callback | <code>function</code> | called when processing is complete for the supplied chunk |

<a name="WDYM+isCLF"></a>

### wdym.isCLF(line) ⇒ <code>Array</code>
Matches the provided line to [standardised](https://en.wikipedia.org/wiki/Common_Log_Format) (ASCII) CLF Log format.

**Kind**: instance method of [<code>WDYM</code>](#WDYM)

| Param | Type | Description |
| --- | --- | --- |
| line | <code>String</code> | the string to match |

**More on the return value**: returns an <code>Array</code> whose contents match the schema below (if the line is in CLF) or ``null``

[ 

  `0`: input,

  `1`: remote host/IP Address of the client,

  `2`: [RFC 1413](https://tools.ietf.org/html/rfc1413) identity of the client,

  `3`: user ID,

  `4`: date,

  `5`: request,

  `6`: HTTP status code,

  `7`: size of the object returned to the client (in bytes),
  
  `...`: miscellaneous
] 