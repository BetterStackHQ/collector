# Exporter patches

`ebpf/Dockerfile` builds each exporter from its release tag and applies the patch with the
exporter's name. Each patch changes only `go.mod` and `go.sum`.

The patches set the versions of Go modules that have security advisories and no exporter
release with the fix:

* All six: `golang.org/x/net` v0.64.0, with the versions of the other `golang.org/x` modules
  that it requires.
* `kafka_exporter`: also `github.com/klauspost/compress` v1.20.2.

`golang.org/x/net` v0.64.0 requires Go 1.26, so the `go` line of five exporters moves to
`1.26.0` (`postgres_exporter` already has it). A higher `go` line changes the defaults of the
Go runtime settings (`GODEBUG`). Each of those five patches adds `godebug default=go1.24` or
`godebug default=go1.25`, the exporter's `go` line before the patch, so the built binary keeps
the same `DefaultGODEBUG` as without the patch. Check it with `go version -m <binary>`.

With the `go 1.26.0` line, `go vet` reports one format string in `mysqld_exporter`
(`collector/binlog.go:119`). The image build does not run `go vet`; the exporter's tests pass
with `go test -vet=off ./...`.

To make a patch again after a version bump: clone the tag, run
`go get golang.org/x/net@<version>` and `go mod tidy`, set the `godebug default` line with
`go mod edit -godebug default=go<old go line>` if the `go` line moved, and save
`git diff -- go.mod go.sum`. Drop a patch when the exporter's release already has the fixed
versions; `git apply` fails in the build when the release changes the same lines.
