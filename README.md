# Argo CD dev-tools

Start, stop, and configure local run of various components.

## Features

- Log in to the cluster using `argocd` command automatically - no need to extract the secret.
  - Password is also copied to clipboard.
- Apply yaml resources from file/directory on start (`--apply-resources`)
- Enable features behind feature flag in a convenient way. Run `./run cd help` for more info.
- Colorize output for easier debugging.
- Reliably kill all spawned processes on `^C`.

## Build

```console
$ go build ./cmd/run/
```

## Start

Run Argo CD locally:

```console
$ ./run cd local
```

Run Argo CD for E2E:

```console
$ ./run cd e2e
```