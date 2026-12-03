<div align="center">
  <table>
    <tr>
      <td>
        <a href="https://ondewo.com/">
            <img width="400px" src="https://raw.githubusercontent.com/ondewo/ondewo-logos/master/ondewo_we_automate_your_phone_calls.png"/>
        </a>
      </td>
    </tr>
    <tr>
       <td align="center">
          <a href="https://www.linkedin.com/company/ondewo"><img width="40px" src="https://cdn-icons-png.flaticon.com/512/3536/3536505.png"></a>
          <a href="https://www.facebook.com/ondewo"><img width="40px" src="https://cdn-icons-png.flaticon.com/512/733/733547.png"></a>
          <a href="https://twitter.com/ondewo"><img width="40px" src="https://cdn-icons-png.flaticon.com/512/733/733579.png"></a>
          <a href="https://www.instagram.com/ondewo.ai/"><img width="40px" src="https://cdn-icons-png.flaticon.com/512/174/174855.png"></a>
       </td>
    </tr>
  </table>
  <h1 align="center">
    ONDEWO T2S Client Go
  </h1>
</div>

## Overview

`ondewo-t2s-client-go` is the Go gRPC client of the ONDEWO T2S (Text-to-Speech) API. It is a
compiled version of the [ONDEWO T2S API](https://github.com/ondewo/ondewo-t2s-api),
generated with the [ONDEWO PROTO COMPILER](https://github.com/ondewo/ondewo-proto-compiler).

ONDEWO APIs use [Protocol Buffers](https://github.com/protocolbuffers/protobuf) version 3 (proto3)
as their Interface Definition Language (IDL) to define the API interface and the structure of the
payload messages. The same interface definition is used for the gRPC version of the API in all
languages, so the service and message names below are the ones documented for the API itself.

Everything under `api/` is **generated**. It is nevertheless committed to this repository, because a
Go module is resolved straight from its version control tree — there is no build step between
`go get` and the consumer's compiler. Hand-written code therefore lives *outside* `api/`.

## Installation

The client is a plain Go module, published to the public module proxy
([`proxy.golang.org`](https://proxy.golang.org)) straight from this repository's release tags — there
is no registry account, no token and no `go install` step in between. Add it to your module with:

```shell
go get github.com/ondewo/ondewo-t2s-client-go/v6@latest   ## or @v6.8.0 to pin an exact release
```

Then import the package of the service you need:

```go
import t2spb "github.com/ondewo/ondewo-t2s-client-go/v6/api/ondewo/t2s"
```

> **The `/v6` is part of the name, not a version selector.** From major version 2 on, a Go module
> path carries its major version as a `/vN` suffix (see
> [the module reference](https://go.dev/ref/mod#major-version-suffixes)). Dropping it is not a
> shorter spelling of the same module — `go get github.com/ondewo/ondewo-t2s-client-go` names a
> *different*, unpublished module and fails with `invalid version: module contains a go.mod file, so
> major version must be compatible`. The suffix moves with the major version of the ONDEWO T2S API,
> so a `7.x` release will be imported as `/v7`, and a program can depend on both at once.

Releases are tagged twice on the same commit: with the ONDEWO release number (`6.8.0`), which is
what the [GitHub releases page](https://github.com/ondewo/ondewo-t2s-client-go/releases) lists and
what the rest of the ONDEWO client fleet uses, and with the `v`-prefixed spelling (`v6.8.0`), which
is the only tag shape Go tooling recognises as a module version. Use the `v`-prefixed one in
`go get`, `go.mod` and anywhere else a version is written.

Nothing needs to be configured for a private proxy or a credential: the module is public, so the
default `GOPROXY=https://proxy.golang.org,direct` and `GOSUMDB=sum.golang.org` resolve and verify it
as they do any other dependency. `make TEST` prints the exact module path and release tag of the
checked-out version.

To work on the client itself:

```shell
git clone https://github.com/ondewo/ondewo-t2s-client-go.git   ## Clone the repository
cd ondewo-t2s-client-go                                        ## Change into the repo directory
make setup_developer_environment_locally              ## Check out submodules, install pre-commit hooks
```

Building and releasing need only `make`, `git`, `docker` and `perl` on the host. The stubs are
generated in the proto compiler image, and every step that needs the Go toolchain or the `gh` CLI runs
in the utils image built from [`Dockerfile.utils`](Dockerfile.utils) (`ondewo-t2s-client-utils-go:<version>`),
which mounts the repository and runs as the invoking user, so nothing it writes is root-owned. The Go
targets themselves (`go_build`, `test`, `vet`, `publish_dry_run`, …) call `go` directly: that is how
they run inside the image, how CI runs its checks, and with a local Go toolchain they work without
docker as well.

## Usage

```go
package main

import (
    "context"
    "log"
    "os"
    "time"

    t2spb "github.com/ondewo/ondewo-t2s-client-go/v6/api/ondewo/t2s"
    "github.com/ondewo/ondewo-t2s-client-go/v6/auth"
    "github.com/ondewo/ondewo-t2s-client-go/v6/client"
)

func main() {
    // client.NewChannel opens a TLS connection, verified against the system trust store, with the
    // ONDEWO connection defaults; see "TLS, mutual TLS and certificates" for a private CA and
    // mutual TLS. auth.WithBearerToken sends the Keycloak access token as
    // `authorization: Bearer <token>` on every call, exactly as the other ONDEWO clients do.
    conn, err := client.NewChannel(
        client.Config{Host: "grpc-t2s.ondewo.com", Port: "443"},
        auth.WithBearerToken(os.Getenv("ONDEWO_T2S_ACCESS_TOKEN")),
    )
    if err != nil {
        log.Fatalf("could not connect: %v", err)
    }
    defer conn.Close()

    ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
    defer cancel()

    // The API has a single service, Text2Speech, with its generated NewText2SpeechClient
    // constructor. Browse api/ondewo/t2s/ for the RPCs it exposes.
    stub := t2spb.NewText2SpeechClient(conn)

    response, err := stub.ListT2SPipelines(ctx, &t2spb.ListT2SPipelinesRequest{})
    if err != nil {
        log.Fatalf("rpc failed: %v", err)
    }
    log.Printf("pipelines: %v", response.GetPipelines())
}
```

## Keycloak authentication (password or offline token)

Instead of handing a static access token to `auth.WithBearerToken`, let the client log in to
Keycloak itself and keep the token fresh. Set the Keycloak triple (`KeycloakURL`, `Realm`,
`ClientID`) on the `client.Config` plus ONE credential, and `client.NewChannel` attaches
`authorization: Bearer <access token>` to every RPC:

```go
// Password (ROPC) login: one grant_type=password with scope=offline_access at start-up.
cfg := client.Config{
    Host: "grpc-t2s.ondewo.com", Port: "443",
    KeycloakURL: "https://keycloak.ondewo.com/auth", Realm: "ondewo-ccai-platform",
    ClientID: "ondewo-t2s-cai-sdk-public",
    Username: os.Getenv("ONDEWO_USER"), Password: os.Getenv("ONDEWO_PASSWORD"),
}

// Offline token: preferred when many processes share one technical user. The start-up is ONE
// grant_type=refresh_token with the handed-off token - no password is ever sent, not even as a
// fallback, so Keycloak's brute-force detection (which counts failed logins) never sees a burst.
cfg = client.Config{
    Host: "grpc-t2s.ondewo.com", Port: "443",
    KeycloakURL: "https://keycloak.ondewo.com/auth", Realm: "ondewo-ccai-platform",
    ClientID: "ondewo-t2s-cai-sdk-public", Username: os.Getenv("ONDEWO_USER"),
    RefreshToken: os.Getenv("ONDEWO_OFFLINE_TOKEN"),
}

conn, err := client.NewChannel(cfg) // a refused login returns *auth.KeycloakAuthenticationError
```

What the provider (`auth.KeycloakTokenProvider`) does, identically in every ONDEWO client SDK:

* It refreshes the access token 30 s before it expires, in a background goroutine and lazily on
  every RPC. Both share one lock and one backoff: after a failed refresh it retries after a jittered
  5 s, 10 s, 20 s ... up to 300 s, sends NO token request in between, and keeps serving the current
  token while it is still valid - so a Keycloak outage neither stalls every RPC nor turns it into a
  token request. Only an expired token that cannot be refreshed fails the RPC (`Unauthenticated`,
  with the `*auth.KeycloakAuthenticationError` text). A failure never ends the background refresh.
* `TokenExpirationInS` bounds how long it refreshes (0 = until the offline session dies);
  `KeycloakInsecureSkipVerify` disables TLS verification of the token endpoint only (for a
  self-signed local Envoy).
* Every connection of the same credentials shares one provider and one login
  (`auth.SharedKeycloakTokenProvider`, keyed by a SHA-256 of the credentials). It is held weakly:
  once no connection uses it, it is collected and its goroutine stops. To stop it deterministically,
  `provider, _ := auth.SharedKeycloakTokenProvider(cfg.KeycloakConfig()); provider.Close()`.
* A partial triple, or a triple with neither `Password` nor `RefreshToken`, is refused before any
  network I/O. Every `fmt` / `slog` rendering of a `client.Config` or `auth.KeycloakConfig` shows
  `Password` and `RefreshToken` as `***REDACTED***`; no log line or error carries a credential.
  Warnings and recoveries are logged through `log/slog` (`Config.Logger`, else `slog.Default()`).
* Without `client.NewChannel`: `auth.NewKeycloakTokenProvider(auth.KeycloakConfig{...})` and
  `grpc.WithPerRPCCredentials(provider)` (TLS only) or `provider.PerRPCCredentials(true)`.

## TLS, mutual TLS and certificates

gRPC encrypts with **TLS**. `client.NewChannel` opens the connection from a `client.Config`; it
behaves like the `ondewo-client-utils` channel helpers of the python SDKs, so one set of certificates
works with every ONDEWO client.

| Mode                                     | `client.Config` fields                                                   |
|------------------------------------------|--------------------------------------------------------------------------|
| Plaintext (not for production)           | `Insecure: true`                                                         |
| TLS, server verified by the system roots | `GrpcCert` empty                                                         |
| TLS, server verified by your CA          | `GrpcCert` = PEM of the CA that signed the server certificate            |
| Mutual TLS                               | `GrpcCert` (or the system roots) plus `GrpcClientCert` and `GrpcClientKey` |

Rules the code enforces:

* `GrpcCert`, `GrpcClientCert` and `GrpcClientKey` hold **PEM content**, **not file paths**. Read the
  files yourself (`os.ReadFile`). A `GrpcCert` that holds no PEM certificate, typically a path, is
  refused with an error.
* `GrpcClientCert` and `GrpcClientKey` go together: setting only one of them is refused by
  `NewChannel` with an error, before gRPC sees either. Both empty means plain server-authenticated
  TLS. A certificate and key that do not form a pair are refused the same way.
* `Insecure: true` with a client certificate is an error instead of silently dropping the identity.
  A plaintext connection otherwise works, and logs a warning naming `host:port` through `log/slog`
  (`Config.Logger`, or `slog.Default()` when it is nil; the package never configures logging).
* No error message contains a PEM, a key or the whole `Config`: they name the field and `host:port`.
* The server certificate is verified against the trust anchors above, and the host you connect to
  must be one of its subject alternative names (SAN). When you connect by IP and the certificate has
  no IP SAN, pass the name to check with `grpc.WithAuthority("<name in the SAN>")` (python:
  `grpc.ssl_target_name_override`).
* A bare IPv6 literal host is bracketed (`::1` connects to `[::1]:50051`); a bracketed host or one
  with a scheme (`dns:///...`, `unix:...`) is used as it is. PEMs with CRLF line endings work.

```go
package main

import (
    "log"
    "os"

    "google.golang.org/grpc"

    "github.com/ondewo/ondewo-t2s-client-go/v6/auth"
    "github.com/ondewo/ondewo-t2s-client-go/v6/client"
)

func mustRead(path string) string {
    content, err := os.ReadFile(path)
    if err != nil {
        log.Fatalf("could not read %s: %v", path, err)
    }
    return string(content)
}

func main() {
    conn, err := client.NewChannel(
        client.Config{
            Host:           "10.0.0.5",
            Port:           "50051",
            GrpcCert:       mustRead("certs/ca.pem"),
            GrpcClientCert: mustRead("certs/client.pem"), // leave both out for server-authenticated TLS
            GrpcClientKey:  mustRead("certs/client.key"),
        },
        grpc.WithAuthority("t2s.example.internal"), // only when connecting by IP
        auth.WithBearerToken(os.Getenv("ONDEWO_T2S_ACCESS_TOKEN")),
    )
    if err != nil {
        log.Fatalf("could not connect: %v", err)
    }
    defer conn.Close()
    // Every generated New<Service>Client takes this one connection: one TCP connection and one
    // TLS handshake for all services.
}
```

Like `grpc.NewClient`, `NewChannel` does not connect: the first RPC does, and a failed handshake
surfaces there as `codes.Unavailable`.

### Connection defaults

`NewChannel` applies the channel defaults of the python SDKs that grpc-go exposes; every
`grpc.DialOption` you pass is applied after them and wins.

| Setting                    | Value                                     | python / grpc-core option                                   |
|----------------------------|-------------------------------------------|-------------------------------------------------------------|
| keepalive ping interval    | 30 s (`client.KeepaliveTime`)             | `grpc.keepalive_time_ms`                                    |
| keepalive ping timeout     | 20 s (`client.KeepaliveTimeout`)          | `grpc.keepalive_timeout_ms` and `grpc.http2.ping_timeout_ms` |
| pings without an RPC       | no (`PermitWithoutStream: false`)         | `grpc.keepalive_permit_without_calls`                       |
| maximum reconnect backoff  | 5 s (`client.MaxReconnectBackoff`)        | `grpc.max_reconnect_backoff_ms`                             |
| maximum message size       | 2³¹−1 bytes, both directions (`client.MaxMessageLength`) | `grpc.max_send_message_length` / `grpc.max_receive_message_length` |

Gaps, documented rather than faked: grpc-go has no `http2.max_pings_without_data` (its client only
pings while an RPC is active, which is what that limit protects), and one keepalive timeout instead
of grpc-core's two. The per-method retry policy of the python SDKs is not configured here: only
gRPC's transparent retries apply, so a non-idempotent call is never sent twice. Pass
`grpc.WithDefaultServiceConfig(...)` to add one.

### A test PKI with openssl

A CA, a server certificate with SANs, and a client certificate with the `clientAuth` extended key
usage. For tests only: the keys are unencrypted.

```bash
openssl req -x509 -newkey ec -pkeyopt ec_paramgen_curve:prime256v1 -nodes -days 365 \
  -subj "/CN=Test CA" -keyout ca.key -out ca.pem

printf 'subjectAltName=DNS:localhost,IP:127.0.0.1\nextendedKeyUsage=serverAuth\n' > server.ext
openssl req -newkey ec -pkeyopt ec_paramgen_curve:prime256v1 -nodes \
  -subj "/CN=localhost" -keyout server.key -out server.csr
openssl x509 -req -in server.csr -CA ca.pem -CAkey ca.key -CAcreateserial -days 365 \
  -extfile server.ext -out server.pem

printf 'extendedKeyUsage=clientAuth\n' > client.ext
openssl req -newkey ec -pkeyopt ec_paramgen_curve:prime256v1 -nodes \
  -subj "/CN=my-client" -keyout client.key -out client.csr
openssl x509 -req -in client.csr -CA ca.pem -CAkey ca.key -CAcreateserial -days 365 \
  -extfile client.ext -out client.pem

chmod 600 *.key
openssl verify -CAfile ca.pem server.pem client.pem
```

The client then uses `ca.pem` / `client.pem` / `client.key`; a server that requires client
certificates uses `server.pem` / `server.key` and trusts `ca.pem` for its clients. The test suite
builds the same PKI in memory with `crypto/x509` on every run (`tests/tls_test.go`).

### TLS security notes

* Every `fmt` verb (`%v`, `%+v`, `%#v`, `%s`, ...) and `log/slog`, with any handler, render a
  `client.Config` with `GrpcClientKey` as `***REDACTED***` and the certificates by their size only.
  An empty key renders empty.
* `encoding/json` writes **every** field of a `client.Config`, `GrpcClientKey` included, **in clear
  text**. Treat a serialized config as a secret (file mode `0600`, never commit it), or better keep
  the key out of it and read it from a file or secret store at startup.
* Keep `client.key` readable by the service user only, and never log the `tls.Config` or the PEMs
  you read.

### TLS troubleshooting

A failed handshake is `codes.Unavailable`; the cause is in the error text:

* **`x509: certificate signed by unknown authority`**: `GrpcCert` is not the CA that issued the
  server certificate, the server does not send its intermediate certificates, or `GrpcCert` is
  empty and the server's CA is not in the system trust store.
* **`x509: cannot validate certificate for <ip> because it doesn't contain any IP SANs`** or
  **`x509: certificate is valid for <names>, not <host>`**: the host you connect to is not in the
  server certificate's SAN. Connect by a name in the SAN, add the SAN, or pass `grpc.WithAuthority`.
* **`remote error: tls: certificate required`**, **`tls: unknown certificate authority`**, or a bare
  `broken pipe` / `connection reset by peer` against a server that requires client certificates: no
  client certificate was presented, or one the server's CA did not issue. The server log names the
  reason. Set `GrpcClientCert` / `GrpcClientKey`.
* **`GrpcCert holds no PEM certificate`** from `NewChannel`: `GrpcCert` holds something that is not
  PEM, typically a file path. Pass the file's content instead.

## Repository structure

```
.
├── api                                    <----- GENERATED - do not edit, `make generate_ondewo_protos` rewrites it
│   └── ondewo
│       └── t2s
│           ├── *.pb.go                    <----- messages (protoc-gen-go)
│           └── *_grpc.pb.go               <----- service stubs (protoc-gen-go-grpc)
├── auth                                   <----- HAND WRITTEN - the `authorization: Bearer` credential and the Keycloak token provider
├── client                                 <----- HAND WRITTEN - client.NewChannel: plaintext, TLS and mutual TLS
├── tests                                  <----- HAND WRITTEN - the go test suite (see Testing below)
├── ondewo-t2s-api                             <----- submodule @ https://github.com/ondewo/ondewo-t2s-api
├── ondewo-proto-compiler                  <----- submodule @ https://github.com/ondewo/ondewo-proto-compiler
├── .github
│   └── workflows
│       └── ci.yml                          <----- tests and lint on every push / PR - no secrets, publishes nothing
├── CONTRIBUTING.md
├── Dockerfile.utils                       <----- the go toolchain + gh CLI image every go/gh step of `make build` and `make release` runs in
├── go.mod                                 <----- module manifest, written by the compiler on the first run
├── go.sum
├── LICENSE
├── Makefile
├── README.md
└── RELEASE.md
```

## Regenerating the stubs

The generated code is produced by the `ondewo-go-proto-compiler` docker image, which is built from
the `ondewo-proto-compiler` submodule. The fixed image tag is the only contract between the two
repositories.

```shell
make update_submodules                      ## git submodule update --init --recursive
make checkout_defined_submodule_versions    ## check out the pins from the Makefile Variables chapter
make update_go_version                      ## derive go.mod's module path, the self-imports and README's versions from the Makefile
make build_compiler                         ## build ondewo-go-proto-compiler:latest from the submodule
make generate_ondewo_protos                 ## generate api/ from ondewo-t2s-api/ondewo
make go_build_via_docker                    ## build the utils image and compile the module in it
```

`make build` runs the whole chain in that order; `make check_build` then asserts that every `.proto`
produced a `*.pb.go`.

A few properties of the generation worth knowing:

* The image copies the mounted input volume into a temporary directory inside the container and
  compiles there, so the protos of `ondewo-t2s-api` are never modified.
* `api/` is **wiped** before every run, so a proto that was renamed or deleted upstream leaves no
  orphaned stub behind. Never put hand-written code below it.
* The Go import path is baked into every generated file by `protoc-gen-go`, so the module path is
  passed to the image as the third positional argument — it cannot be fixed up afterwards.
* `go.mod` and `go.sum` are written by the image **only when this repository has neither**. Once
  they are committed they are yours to maintain; the image prints the module requirements of the
  generated stubs at the end of every run so a drift is visible.
* Generation needs no network: every module the stubs are compiled against was pre-downloaded when
  the image was built.
* The compiler container runs as the invoking user (`--user`), so the generated files are never
  root-owned and no `sudo` is needed afterwards.

## Testing

```shell
make check_stubs            ## assert the generated stubs are committed
make test_via_docker        ## gofmt, go vet and test_coverage below, in the utils image (no local go needed)
make test                   ## go test over every package
make test_coverage          ## the same suite under -race, plus the hand-written coverage gate
make test_coverage_generated ## report (never gate) how much of api/ the suite exercises
```

The suite lives in `tests/` — never below `api/`, which is wiped on every regeneration — and needs
neither a network nor a running ONDEWO server. gRPC connections are made over an in-memory
`bufconn` listener, so a client stub, a server stub and a real HTTP/2 connection are exercised
in-process.

What it asserts about the **generated** code:

* `SynthesizeRequest` — a string scalar, a nested `RequestConfig`, two enums carried inside oneofs,
  a proto3 `optional` field and a well-known `google.protobuf.Struct` — survives `proto.Marshal` →
  `proto.Unmarshal` unchanged, and a truncated payload is rejected;
* the repeated nested messages of a `CustomPhonemizerProto` survive the same round trip;
* a proto3 `optional` scalar keeps its explicit presence — an explicitly set `""` is transmitted and
  arrives as a non-nil pointer, while an unset field stays `nil`. This is the distinction the
  angular target of the same compiler once lost, which made `false`/`0`/`""` unsendable;
* the enum zero value is pinned. T2S has **no** `*_UNSPECIFIED` enum at all — `AudioFormat`'s zero
  member is `wav` and `Pcm`'s is `PCM_16`, both real choices — so the test pins those members by
  name rather than assuming the convention;
* the `grpc.ServiceDesc` of `ondewo.t2s.Text2Speech` (from `protoc-gen-go-grpc`) lists exactly the
  RPCs its proto descriptor (from `protoc-gen-go`) does — the two plugins run separately and each
  half compiles on its own, so a disagreement is otherwise invisible;
* the generated `NewText2SpeechClient` binds to a connection, and every generated **unary** stub is
  actually called over the wire and has to come back as `codes.Unimplemented` — 18 of them for this
  product, which proves each one marshals its request and builds a method name the transport
  accepts. The one bidirectional RPC, `StreamingSynthesize`, is covered by its own test;
* an RPC answered by a fake server round-trips its response, and one the server leaves to the
  generated `UnimplementedText2SpeechServer` base type reports `codes.Unimplemented`;
* the compiled `.proto` file is registered in the global descriptor registry as proto3.

What it asserts about the **hand-written** `client` package (`tests/tls_test.go`), with real
handshakes against an in-process gRPC server on a loopback port and a PKI generated per run:
plain TLS, mutual TLS, a server requiring a client certificate refusing a client without one or
with one from an unrelated CA, a wrong CA and an empty `GrpcCert` (system roots) failing the
handshake as `codes.Unavailable`, CRLF PEMs, IPv6 `[::1]` (skipped without an IPv6 loopback),
`grpc.WithAuthority`, the bearer token over TLS and a message above gRPC's 4 MiB default; and,
before gRPC is reached, half a client identity, a plaintext channel with an identity, a path in
`GrpcCert` and a mismatched key refused with messages that carry no PEM, the insecure warning
naming `host:port`, and every `fmt` / `slog` rendering of a `Config` redacting the key.
`tests/release_notes_test.go` pins the `RELEASE.md` slice `make build_gh_release` publishes.

**Coverage.** The threshold (`COVERAGE_THRESHOLD` in the `Makefile`, currently **100%**) is
enforced over the hand-written packages only — `auth/` and `client/` — because everything below `api/` is machine
output: gating on it would measure how much of protoc's output a test happens to walk. The stubs
are still exercised for real, as listed above; `make test_coverage_generated` prints their figure
(**15.5%** of generated statements at the time of writing) for the record. `make test_coverage` also
fails if it ends up measuring no hand-written function at all, so a deleted package cannot turn the
gate into a green no-op.

`.github/workflows/ci.yml` runs these targets except `test`, which `test_coverage` supersedes, and
`test_via_docker`, because it installs go with `actions/setup-go` instead. It runs them on
`ubuntu-latest` against the go directive of `go.mod` and the toolchain the compiler image generates
with. It does **not** build the compiler image or check out the submodules: it builds and tests the
committed stubs, which is what a consumer of the module gets. CI is a test and lint gate only — it
uses no secret, and it never tags, packages or publishes anything.

## Release

A release runs entirely on the release host, driven by the `Makefile` — CI tags, packages and
publishes nothing, and nothing has to be approved or clicked by hand. See `make help` for the full
list of targets.

```shell
make ondewo_release                         ## credentials from the devops-accounts repo, then `make release`
```

The host needs `make`, `git` (with SSH access to GitHub and to Bitbucket, where
`ondewo-devops-accounts` lives), `docker` and `perl`; every step that needs `go` or `gh`
runs in the utils image. `make release` runs, in this order:

1. **Credentials** — `check_gh_credentials` fails when `GITHUB_GH_TOKEN` is empty or still the
   placeholder, and `validate_release_credentials_via_docker_image` then asks GitHub with one
   read-only call (`gh api repos/ondewo/ondewo-t2s-client-go`) whether the token is valid and may
   push to this repository. A revoked token stops the release here (HTTP 401 `Bad credentials`),
   before anything is pushed.
2. **Checks, build and tests** — `check_release_notes`, `build` (stubs in the compiler image,
   `go build` in the utils image), `check_build`, `check_go_module_path` and `test_via_docker`.
3. **Commit** — the generated stubs and the version-bearing files are committed as
   `PREPARING FOR RELEASE <version>`. A failing commit stops the release instead of letting the
   tags name the previous commit.
4. **Publication rehearsal** — `publish_dry_run_via_docker` on that commit (see below), the last
   step before anything is pushed.
5. **Push** — `master`, the release branch and **two** tags for the same commit: the ONDEWO release
   tag (`6.8.0`) and the `v`-prefixed tag Go tooling requires (`v6.8.0`). The `v` tag *is* the
   published module.
6. **Module proxy** — `publish_go_module_via_docker` asks `proxy.golang.org` for the new version,
   with a short retry. A failure only prints a warning: the module is released once its tag is
   pushed, and the proxy fetches the tag on the first `go get` anyway.
7. **GitHub release, last** — created from the matching `RELEASE.md` entry, so a GitHub release
   exists only for a version whose every earlier step succeeded.

`make ondewo_release` runs `make update_go_version` first (and `make build` runs it again), so a
release for which only `ONDEWO_T2S_VERSION` in the `Makefile` was changed, as ondewo-t2s-api's
`release_all_clients` does, still commits a `go.mod`, self-imports and README that agree with the tag.

### How publishing works, and what it costs

Nothing is uploaded. `proxy.golang.org` clones the tag on the first request for it and serves a zip
of exactly what git has under that tag, so **the tag *is* the published artifact** and there is no
registry account to own, no namespace to claim and no publishing credential to rotate. The whole
correctness question is therefore about the tag:

* it must be spelled `v<semver>` — `6.8.0` alone is not a Go module version;
* the module path in `go.mod` must end in `/vN` matching the tag's major version, and that path is
  baked by `protoc-gen-go` into every generated import, so it cannot be patched after generation —
  `make generate_ondewo_protos` passes it to the compiler image as the third positional argument;
* everything a consumer compiles has to be *committed*, because the proxy never sees a working tree.

Each of those is a gate rather than a convention:

```shell
make check_go_module_path   ## go.mod and every self-import carry the /vN that ONDEWO_T2S_VERSION implies
make check_release_notes    ## RELEASE.md has an entry for this version (`gh release create -n ""` would not complain)
make publish_dry_run        ## rehearse the whole publication, without credentials
```

`make publish_dry_run` is the interesting one. It packs `git archive HEAD` into the module zip the
proxy would serve, publishes it through a throwaway `file://` module proxy, and then resolves and
compiles it from a consumer module outside this tree under the real release version — so a module
path that disagrees with the tag, a self-import missing its suffix, or generated code that never
reached the commit all fail here instead of at a stranger's `go get`. It needs no secret of any
kind, and the network only for the module's dependencies, as any `go get` does. `make release` runs
it on the release commit, before anything is pushed; run it yourself (or
`make publish_dry_run_via_docker`) after committing a change to the stubs or to `go.mod`.

### Credentials

The release uses exactly one credential, and it buys the **GitHub release**, not the module:

| Variable | Where it comes from | What it is for |
| --- | --- | --- |
| `GITHUB_GH_TOKEN` | `ondewo-devops-accounts/account_github.env` | the validity check before the first push, and `gh release create` — the GitHub release page and its notes |

It lives only in `ondewo-devops-accounts`. `make ondewo_release` clones that repository, reads only
the `GITHUB_GH_TOKEN=` line of `account_github.env` and passes it into `make release`
(`clone_devops_accounts` + `run_release_with_devops`), which hands it to the utils container through
the environment (`docker run -e GITHUB_GH_TOKEN`), never on the `docker` command line. The clone is
gitignored and removed after a successful release. The working default in the `Makefile` is the
placeholder `ENTER_YOUR_TOKEN_HERE`, and a real token is never committed. No GitHub repository or
organisation secret is used anywhere: CI only tests, and needs none.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

Apache License 2.0 — see [LICENSE](LICENSE).
