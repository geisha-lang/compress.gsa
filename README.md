# compress.gsa (`geisha-lang/compress.gsa`)

Pure-Geisha **DEFLATE (RFC 1951)**, **zlib (RFC 1950)**, **gzip (RFC 1952)**, **CRC-32**, and **Adler-32** compression and decompression library, portable across `native` (Linux / macOS / Windows), `wasm32`, and `js` with zero C FFI dependencies.

## Features

- **Binary-safe `Bytes` & `ByteBuf`**: safe for arbitrary `0x00..0xFF` binary payloads (no NUL truncation), with conversions for `String`, `List Int`, `Vec Int`, and hex.
- **Checksums**:
  - **CRC-32** (IEEE 802.3 / RFC 1952, 256-entry table-driven): `crc32`, `crc32Update`, `crc32UpdateSlice`, `crc32String`, `crc32List`
  - **Adler-32** (RFC 1950, chunked modulo): `adler32`, `adler32Update`, `adler32UpdateSlice`, `adler32String`, `adler32List`
- **DEFLATE (RFC 1951)**:
  - **Decompression** (`inflate`, `inflateAt`, `inflateList`): Stored (`BTYPE=00`), Fixed Huffman (`BTYPE=01`), and Dynamic Huffman (`BTYPE=10`) with strict canonical tree and bounds validation.
  - **Compression** (`deflate`, `deflateLevel`, `deflateString`, `deflateList`): compression levels `0..9` (`0` Stored, `1` fast LZ77 + Fixed/Stored, `6` balanced LZ77 + lazy matching + Dynamic/Fixed/Stored Huffman, `9` deepest hash chain + Dynamic Huffman).
- **zlib (RFC 1950)**: `zlibCompress`, `zlibCompressLevel`, `zlibCompressString`, `zlibCompressList`, `zlibDecompress`, `zlibDecompressList` (validates `CMF`, `FLG`, `FCHECK`, `FDICT`, exact trailer alignment, and Adler-32).
- **gzip (RFC 1952)**: `gzipCompress`, `gzipCompressLevel`, `gzipCompressString`, `gzipCompressList`, `gzipDecompress`, `gzipDecompressList` (supports `FEXTRA`, `FNAME`, `FCOMMENT`, `FHCRC`, concatenated multi-member streams, and validates CRC-32 + ISIZE).
- **Structured Errors**: all malformed, truncated, out-of-bounds, or checksum-mismatched inputs return `Result _ CompressError` without panicking.

## Usage

Add to your `geisha.toml`:

```toml
[deps]
compress = { git = "github.com/geisha-lang/compress.gsa", version = "0.1.0" }
```

```geisha
use std.result.{Ok, Err}
use compress.{
    bytesFromString, bytesToString,
    crc32String, adler32String, u32ToHex,
    zlibCompress, zlibDecompress,
    gzipCompressLevel, gzipDecompress,
    compressErrorToString,
}

def main(): Void = {
    printLn("CRC32:   " + u32ToHex(crc32String("123456789")));
    printLn("Adler32: " + u32ToHex(adler32String("Wikipedia")));

    let raw = bytesFromString("Hello, Geisha compress.gsa!");
    let z = zlibCompress(raw);
    match zlibDecompress(z) {
        Ok(out) -> printLn("zlib: " + bytesToString(out)),
        Err(e) -> printLn("error: " + compressErrorToString(e)),
    };

    match gzipCompressLevel(raw, 9) {
        Ok(g) -> match gzipDecompress(g) {
            Ok(out) -> printLn("gzip: " + bytesToString(out)),
            Err(e) -> printLn("error: " + compressErrorToString(e)),
        },
        Err(e) -> printLn("error: " + compressErrorToString(e)),
    }
}
```

## Development

```sh
geisha check
geisha doc compress
geisha test
```

The test suite includes both a portable pure-Geisha unit test suite (`tests/spec.gsa`, verified on `native`, `js`, and `wasm32`) and a live cross-implementation interoperability suite (`tests/interop.gsa`) against Python 3's standard `zlib` and `gzip` modules.
