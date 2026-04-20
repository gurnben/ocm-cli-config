# CLAUDE.md

<!-- Canonical source: AGENTS.md. This file is auto-generated for Claude Code compatibility. -->

This file provides guidance to AI coding assistants when working with this repository.

## Project Overview

A Go library for loading and saving OCM CLI configuration files. Used by `ocm-cli` and other OCM tools to manage user configuration (tokens, API URLs, credentials).

## Build & Test Commands

```bash
make test            # Run all tests
make fmt             # Format Go source code
```

## Architecture

- Single-package library at the root level
- Handles reading/writing `~/.config/ocm/ocm.json` configuration
- Provides typed configuration structs and serialization

## Key Conventions

- Module path: `github.com/openshift-online/ocm-cli-config`
- Pure library — no main package or CLI
- Keep the API surface minimal and backward-compatible
