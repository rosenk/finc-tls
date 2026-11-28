# finc-tls

TLS 1.3 / HTTPS client bindings for FinCore (`libssl.so.3` + `libcrypto.so.3` via direct C FFI, zero GC), paired with `std/net/dns`.

## Installation

```bash
finc get github.com/rosenk/finc-tls@v0.1.0
```

`finc.mod` automatically inherits `link ssl` and `link crypto`.

## Usage

```go
import "github.com/rosenk/finc-tls"

var resp [16384]byte
n := tls.HTTPSGet(ctx, net, fs, "example.com", "/", resp[:])?
```

## Test

```bash
finc test -v .
```
