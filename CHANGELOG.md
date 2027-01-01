# Changelog

## 0.4.1

The first public release. Nothing changes for a program that uses 0.4.0: only the comments, the README and this file are new.
It needs otel 0.3.1.

## 0.4.0

It needs zysu 0.5.5 and otel 0.3.

- A transaction that is undone because its process ended without a commit is reported with `Log`, and no longer straight on
  standard error.
