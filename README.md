# compress

Deflate and gzip compression for Velocodex, implemented in pure Velo with no
compiler intrinsics beyond the standard library.

The encoder emits a valid deflate stream (LZ77 over a 32 KiB window, fixed
Huffman codes) and the decoder reads any conforming stream, so data
compressed here opens with `gunzip`/zlib and data compressed elsewhere
decodes here.

## Modules

| import | contents |
|---|---|
| `pkg:compress` | facade: encoder and decoder |
| `pkg:compress/deflate` | `deflate_encode`, `gzip_encode` (RFC 1951, RFC 1952) |
| `pkg:compress/inflate` | `gzip_decode`, `gzip_decode_or_err`, CRC-32 |

## Installation

```toml
# your project's velo.toml
[dependencies]
compress = "github:ZFOURTYONE2716/velo-compress"
```

## Quick start

```velo
import "pkg:compress"

var gz = gzip_encode("hello hello hello")       // gzip container
var back = gzip_decode(gz)                      // "hello hello hello"

var raw = deflate_encode(payload)               // raw deflate stream
```

`gzip_decode_or_err` reports the reason a stream was rejected:

```velo
var err: [Str] = make_array(1, "")
var out = gzip_decode_or_err(gz, err)
if len(err[0]) > 0:
    println("bad stream: " + err[0])
```

## Compression

Import the facade without an alias: the names (`gzip_encode`,
`deflate_encode`, ...) are already unambiguous.

The encoder is a single fixed-Huffman block: matches of 3 to 258 bytes are
found through a 4096-entry hash table with chained candidates (96 deep) over
the 32 KiB window. On text this is typically 8-12x smaller; binary data
compresses less. Dynamic Huffman coding would shrink the output further and
is a later optimization - the stream format does not change.

## Correctness

- Round trip: every test input decodes back to the original bytes.
- Interoperability: encoder output decodes with Python's `gzip`, and Python's
  `gzip.compress` output decodes with `gzip_decode`.
- The decoder verifies the gzip CRC-32 and length trailer and rejects
  truncated or corrupted streams.

## Requirements

Velocodex with the standard library.

## Testing

```sh
velocodex run tests/compress_smoke.velo
```
