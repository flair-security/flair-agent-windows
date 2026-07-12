# flair-agent-windows

flair-agent-windows is FLAIR's Windows capture agent: it uses Event Tracing for Windows (ETW) and Npcap to observe network activity and produces the same `Flow` struct as the Linux agent, over the same contract to `flair-core`. It gives FLAIR platform reach beyond Linux; see the [FLAIR org overview](https://github.com/flair-security/.github) for how it fits with `flair-agent`.

**Status:** pre-MVP scaffolding and explicitly on the roadmap ("future"), not active development — Windows support is planned to follow once the Linux MVP (`flair-agent` + `flair-core` + `flair-ui`) is solid.

## Stack

- Go 1.24+
- Windows ETW (Event Tracing for Windows), Npcap
- Requires Windows 11 23H2+ / Windows Server 2022+
- Requires `SeSecurityPrivilege` or Administrator

## Getting started

```bash
# Build (Windows target — cross-compile from Linux possible)
GOOS=windows GOARCH=amd64 go build -tags windows ./...

# Unit tests (Linux CI — Windows-specific code gated behind build tags)
go test ./...

# Windows-only integration tests (requires a Windows CI runner)
go test -tags windows,integration ./...

# Linter
golangci-lint run --build-tags windows ./...
```

## Documentation

Docs live in [flair-docs](https://github.com/flair-security/flair-docs) — the docs site itself is still under construction.

## Contributing

See the org-wide [CONTRIBUTING.md](https://github.com/flair-security/.github/blob/main/CONTRIBUTING.md).

## Security

See the org-wide [SECURITY.md](https://github.com/flair-security/.github/blob/main/SECURITY.md) for how to report vulnerabilities.

## License

GNU General Public License v3.0. Like the other agents, the intended licence here is GPL v3 with an internal-use exception; that clause hasn't been drafted yet, so the [LICENSE](LICENSE) file is plain, unmodified GPLv3 for now — see the note at the top of the file.
