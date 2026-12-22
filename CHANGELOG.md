## v0.1.3 - 2025-06-12

### Added
- New features go here

### Changed
- Changes go here

### Fixed
- Bug fixes go here


## [1.2.0](https://github.com/Qbandev/infura-mcp-server/compare/v1.1.0...v1.2.0) (2026-12-22)


### Features

* **networks:** sync supported Infura EVM endpoints with latest docs ([#164](https://github.com/Qbandev/infura-mcp-server/issues/164)) ([16b3f80](https://github.com/Qbandev/infura-mcp-server/commit/16b3f80b609cb7475234fdeedcacd6a64fd0d9ba))

## [1.1.0](https://github.com/Qbandev/infura-mcp-server/compare/v1.0.6...v1.1.0) (2026-02-05)


### Features

* **tools:** add response formatting, pagination, and improved defaults ([#70](https://github.com/Qbandev/infura-mcp-server/issues/70)) ([50a8aa2](https://github.com/Qbandev/infura-mcp-server/commit/50a8aa2aba2bcb68bf24f5ec8dfa4ce8e6b5224e))


### Bug Fixes

* **security:** address CI/CD vulnerabilities and add comprehensive tests ([#68](https://github.com/Qbandev/infura-mcp-server/issues/68)) ([6c63dc1](https://github.com/Qbandev/infura-mcp-server/commit/6c63dc173ce3c33df8722bb7eb02c16476900b66))

## [1.0.6](https://github.com/Qbandev/infura-mcp-server/compare/v1.0.5...v1.0.6) (2026-01-02)


### Bug Fixes

* **ci:** update manual npm-publish workflow for OIDC authentication ([5e5c8c0](https://github.com/Qbandev/infura-mcp-server/commit/5e5c8c033b7316df64842558d9a39bd0843d298e))
* **ci:** update manual npm-publish workflow for OIDC authentication ([03cb0ce](https://github.com/Qbandev/infura-mcp-server/commit/03cb0cec5fb9a2969cd96039de736b65141dbf03))

## [1.0.5](https://github.com/Qbandev/infura-mcp-server/compare/v1.0.4...v1.0.5) (2026-01-02)


### Bug Fixes

* correct repository URL case to match GitHub organization ([7bd66f2](https://github.com/Qbandev/infura-mcp-server/commit/7bd66f2dbdf70f691fac958152e4f6a5e94bcf97))
* correct repository URL case to match GitHub organization ([c999795](https://github.com/Qbandev/infura-mcp-server/commit/c9997953b380e0a27a93abb57df099cd235d740b))

## [1.0.4](https://github.com/Qbandev/infura-mcp-server/compare/v1.0.3...v1.0.4) (2026-01-02)


### Bug Fixes

* **ci:** upgrade npm to 11.7.0 for OIDC authentication support ([a4dad1a](https://github.com/Qbandev/infura-mcp-server/commit/a4dad1a728edf6dce6539a378a46e77f635cbeb5))
* **ci:** upgrade npm to 11.7.0 for OIDC authentication support ([209a738](https://github.com/Qbandev/infura-mcp-server/commit/209a738a9927cbec55cfcdae657601c59ac5955e))

## [1.0.3](https://github.com/Qbandev/infura-mcp-server/compare/v1.0.2...v1.0.3) (2026-01-02)


### Bug Fixes

* **ci:** remove registry-url from setup-node for OIDC auth ([b34a412](https://github.com/Qbandev/infura-mcp-server/commit/b34a412ed9a97d60f20dbc6d7d8a8cf56f6e8bd7))
* **ci:** remove registry-url from setup-node for OIDC auth ([735d068](https://github.com/Qbandev/infura-mcp-server/commit/735d068b94bbc024e38451f13b73aa70abc9dad4))

## [1.0.2](https://github.com/Qbandev/infura-mcp-server/compare/v1.0.1...v1.0.2) (2026-01-02)


### Bug Fixes

* **ci:** remove NODE_AUTH_TOKEN for npm OIDC publishing ([5747bf2](https://github.com/Qbandev/infura-mcp-server/commit/5747bf232d9ad3f8e5cf867c80cb92be6931d200))
* **ci:** remove NODE_AUTH_TOKEN for npm OIDC publishing ([b883011](https://github.com/Qbandev/infura-mcp-server/commit/b8830118f32a6eadc92bf1afb91ec158d9c8587f))

## [1.0.1](https://github.com/Qbandev/infura-mcp-server/compare/v1.0.0...v1.0.1) (2026-01-02)


### Bug Fixes

* **docs:** update README to reflect v1.0.0 release ([f79ad52](https://github.com/Qbandev/infura-mcp-server/commit/f79ad5244b72b348a5a47185a3d6ffe04ff132c2))

## [1.0.0](https://github.com/Qbandev/infura-mcp-server/compare/v0.2.1...v1.0.0) (2026-01-02)


### ⚠ BREAKING CHANGES

* **transport:** SSE transport deprecated, use --http flag for HTTP mode

### Features

* **transport:** migrate from SSE to Streamable HTTP transport ([aaf7d6b](https://github.com/Qbandev/infura-mcp-server/commit/aaf7d6b08e4132349a32e54bfd95f8feedcd6df3))
* **transport:** migrate from SSE to Streamable HTTP transport ([26a9340](https://github.com/Qbandev/infura-mcp-server/commit/26a93407e7e053160f263879ec926816d478e8e2))


### Bug Fixes

* address Copilot code review suggestions ([ec496d4](https://github.com/Qbandev/infura-mcp-server/commit/ec496d4a9ca2fb8e9bef0d5c8446e1262974ea36))
* address valid Copilot review suggestions ([ebaaa0e](https://github.com/Qbandev/infura-mcp-server/commit/ebaaa0ebf6a8ea1ecf8c87d65b632c3afe62ac2a))
* improve test strictness and graceful shutdown ([0546e93](https://github.com/Qbandev/infura-mcp-server/commit/0546e93430d66bcbacaba500f8ffef7c7471d75d))
* rename SSE to event stream in comment ([dd68b17](https://github.com/Qbandev/infura-mcp-server/commit/dd68b171670752ee10df8cda307bfde6d3d83b5a))
* **server:** close HTTP server on graceful shutdown ([6f27b21](https://github.com/Qbandev/infura-mcp-server/commit/6f27b2189963406f3d0ea19527ee488adab39ee8))
* **server:** improve HTTP transport robustness ([7232cec](https://github.com/Qbandev/infura-mcp-server/commit/7232cec9456d1e74db6503613ff3859495dd7bd1))
* **tools:** use ValidationError for consistent error handling ([810fb4a](https://github.com/Qbandev/infura-mcp-server/commit/810fb4ae26080f176fa24e992d66983fccad232e))

## [0.2.1](https://github.com/Qbandev/infura-mcp-server/compare/v0.2.0...v0.2.1) (2025-06-13)


### Bug Fixes

* **test:** remove references to non-existent tools ([f0ca432](https://github.com/Qbandev/infura-mcp-server/commit/f0ca432bbf128ba1f606d5a1724e68e5a08b0ca9))

## [0.2.0](https://github.com/Qbandev/infura-mcp-server/compare/v0.1.3...v0.2.0) (2025-06-12)


### Features

* add Release Please for automated releases ([fbca697](https://github.com/Qbandev/infura-mcp-server/commit/fbca697545a3b97f452a7492b67fc5f5059ac739))


### Bug Fixes

* add permissions documentation for Release Please ([30fe3ca](https://github.com/Qbandev/infura-mcp-server/commit/30fe3ca8546db44fe98b490743a9ec79c1a91e46))

## v0.1.2 - 2025-06-12

### Added
- New features go here

### Changed
- Changes go here

### Fixed
- Bug fixes go here


# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## v0.1.1 - 2025-06-09

### Added
- Initial release
- Infura MCP Server with 29 read-only Ethereum JSON-RPC tools
- Support for 30+ networks including Ethereum, Polygon, Arbitrum, Base, Optimism
- SSE and stdio transport modes
- Docker support
- Enhanced error handling and logging
