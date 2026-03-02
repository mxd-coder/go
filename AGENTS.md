# AGENTS.md

## Cursor Cloud specific instructions

This is the **Go programming language source repository** — the official Go toolchain, compiler, standard library, and tools (Go 1.19-dev).

### Building

Build the toolchain from `/workspace/src` using `./make.bash`. This requires a bootstrap Go compiler (≥1.17); the system Go at `/usr/lib/go-1.22` satisfies this. Set `GOROOT_BOOTSTRAP=/usr/lib/go-1.22` if the auto-detection doesn't find it. The build takes ~60s and produces binaries in `/workspace/bin`.

### Using the built toolchain

Always use `/workspace/bin/go` (not the system `/usr/bin/go`) when working with this source tree. Prepend to PATH:

```
export PATH="/workspace/bin:$PATH"
```

Standard library packages live under `/workspace/src/` and use the module name `std`. Run commands from `/workspace/src`:

```
cd /workspace/src
go test <package>    # e.g. go test fmt, go test encoding/json
go vet <package>     # lint check
```

### Testing

- **Single package**: `go test <pkg>` (e.g. `go test fmt`)
- **Full suite**: `cd /workspace/src && ./all.bash` (builds + runs all tests; takes 10+ min)
- **Tests only** (after build): `cd /workspace/src && ./run.bash`
- `go vet` serves as the lint tool for Go source.

### Gotchas

- `GOROOT` is automatically set to `/workspace` by the built binary; do not override it.
- The vendored `x/` dependencies in `src/vendor/` and `src/cmd/vendor/` are checked into the repo — no `go mod download` step is needed.
- If the source tree changes (e.g. modifying compiler or runtime), you must rebuild via `./make.bash` before testing.
- CGO is enabled by default and requires `gcc` (present on the VM).
