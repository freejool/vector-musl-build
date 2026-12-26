# vector-musl-build

Builds Vector for only two targets on GitHub Actions standard runners:

- `x86_64-unknown-linux-musl` (ubuntu-24.04, 4 vCPU / 16 GB)
- `aarch64-unknown-linux-musl` (ubuntu-24.04-arm, 4 vCPU / 16 GB)

The workflow checks out [vectordotdev/vector](https://github.com/vectordotdev/vector)
at a chosen ref (default `master`) and uses upstream's own native Alpine
builder (`cargo vdev build linux <target>`), which compiles with
`--no-default-features --features target-<triple>`, verifies the binary is
statically linked, and smoke-tests it. The resulting `.tar.gz` packages are
uploaded as workflow artifacts.

Run it from the Actions tab ("Build Vector (musl only)" → Run workflow),
optionally specifying a Vector branch, tag, or commit SHA.
