A Cargo.lock for each pinned Rust source that commits none, made by `./build update` when its revision
changes. Empty while every pinned source commits its own.

`goproxy/` holds the go.mod of Go modules that were deleted upstream but that a pinned source's module graph
still names, laid out as a Go module proxy. `tools/deps.py` asks it first. Go checks each file against the
source's own go.sum.

- `github.com/breez/lspd`: named by Blixt's LND through breez; its repository is gone and proxy.golang.org has no copy.
