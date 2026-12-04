# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project follows [Semantic Versioning](https://semver.org/).

## [1.2.0] - 2026-12-04

First release with notes.

### Added

- Detection of Claude Code usage limits in VS Code terminals, with automatic continuation after the reset.
- Daily scheduled continuation at one or more times.
- One-time messages for the next send or at a scheduled time.
- Message profiles, per-terminal pause, retry backoff, and a recent activity view.
- Status bar indicator, optional notifications and sound.
- Manual command to set a reset time when detection misses it.
