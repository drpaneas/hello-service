# Hello Service

![Hello Service logo](docs/static/img/logo.png)

[![CI](https://img.shields.io/github/actions/workflow/status/drpaneas/hello-service/ci.yml?branch=main&label=ci)](https://github.com/drpaneas/hello-service/actions/workflows/ci.yml)
[![Docs](https://img.shields.io/github/actions/workflow/status/drpaneas/hello-service/docs-pages.yml?branch=main&label=docs)](https://github.com/drpaneas/hello-service/actions/workflows/docs-pages.yml)
[![Release](https://img.shields.io/github/v/release/drpaneas/hello-service?label=release)](https://github.com/drpaneas/hello-service/releases)
[![License](https://img.shields.io/github/license/drpaneas/hello-service)](LICENSE)
[![Go Version](https://img.shields.io/badge/go-1.26-00ADD8?logo=go)](go.mod)

Hello Service is a Cursor-first Go workflow toolkit for spec-driven, issue-sized delivery with GitHub control-plane integration.

## What This Repo Contains

- `cmd/cursor-go-workflow`: the bootstrap CLI
- `.cursor/`: commands, rules, agents, and the self-improving skill scaffold
- `docs/`: Hugo documentation published through GitHub Pages
- `.github/workflows/`: CI, docs, and release automation

## Quick Start

```bash
go run ./cmd/cursor-go-workflow init --target .
go test ./...
```

## Workflow Highlights

- OpenSpec-first planning and verification
- one issue per PR with human merge gates
- dual-model orchestration design
- milestone-based releases with GoReleaser
- self-improving project skill with rewrite safeguards
