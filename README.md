# Align

[![Build](https://github.com/gomicro/align/actions/workflows/build.yml/badge.svg?branch=main)](https://github.com/gomicro/align/actions/workflows/build.yml?query=branch%3Amain)
[![Go Reference](https://pkg.go.dev/badge/github.com/gomicro/align.svg)](https://pkg.go.dev/github.com/gomicro/align)
[![Release](https://img.shields.io/github/v/release/gomicro/align)](https://github.com/gomicro/align/releases/latest)
[![License](https://img.shields.io/github/license/gomicro/align)](LICENSE.md)

Align runs Git operations across multiple repositories from a single command.

## Primary Use Case

When several sibling repositories need the same Git operation, run it once
from their parent directory instead of repeating it in each repository.

## Usage

Git must be installed and available on `PATH`. Run `align --help` for supported
commands and options.
