# CLAUDE.md

## Project

clown-code is a Go CLI application.

## Toolchain

This project uses [mise](https://mise.jdx.dev/) to manage the toolchain. Run `mise install` to install all required tools (Go, prek).

## Development

ALWAYS run the following checks as part of the development process and before committing:

```sh
go build ./...
gofmt -l -w .
go vet ./...
go test ./...
```

These checks are also configured as pre-commit hooks via [prek](https://prek.j178.dev/). Install the hooks with:

```sh
prek install
```

## CI

CI runs all pre-commit hooks via GitHub Actions on every push and pull request.
