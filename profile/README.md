# ConvexityOS

Local-first AI infrastructure (**Vitna**) and point-in-time financial intelligence (**Convexity**).

Every open-source tool we publish follows the same contract: deterministic where possible, fail-closed on untrusted inputs, offline-verifiable receipts, and zero silent phone-home.

## Vitna: Open AI Infrastructure

| Repository | What it does | Install / Release |
|---|---|---|
| [`vitna-anchor`](https://github.com/convexityos/vitna-anchor) | Pure C + CUDA MoE inference engine. Runs Qwen3-30B-A3B 1.6x-2.8x faster than `llama.cpp` on an 8GB RTX 3070 and serves Anthropic `/v1/messages` + OpenAI Responses API for Claude Code and Codex. | [Releases](https://github.com/convexityos/vitna-anchor/releases) / `brew install convexityos/tap/vitna-anchor` |
| [`vitna-runtime-rs`](https://github.com/convexityos/vitna-runtime-rs) | Single-binary (~8 MB) Apache-2.0 Rust LLM gateway data plane: offline Ed25519 signed policy verification, prompt-cache-sticky auto-routing, OpenAI/Anthropic proxy, virtual keys, egress guardrails, Prometheus & OTLP, and zero calls to `vitna.ai`. | [Releases](https://github.com/convexityos/vitna-runtime-rs/releases) / `brew install convexityos/tap/vitna-runtime-rs` |
| [`switchyard`](https://github.com/convexityos/switchyard) | Zero-dependency, deterministic, prompt-cache-aware LLM router (`model: "auto"`) with shadow mode, `switchyard replay` over historical traffic, text-free ledger, and reproducible GPQA/MT-Bench benchmarks. | [Releases](https://github.com/convexityos/switchyard/releases) |
| [`vitna-local`](https://github.com/convexityos/vitna-local) | Single-binary Apache-2.0 Rust web reader, concurrent crawler, site mapper, local Web API v1 server, and native stdio MCP server with PII redaction and prompt-injection stripping. | `npx -y vitna-local` / `brew install convexityos/tap/vitna-local` / `pip install vitna-local` |
| [`vitna-code`](https://github.com/convexityos/vitna-code) | Local-first, tamper-evident Rust coding agent with OS-keychain credentials, OCI sandboxing, `am/1` spend mandates, and offline-verifiable Merkle receipts. | [Releases](https://github.com/convexityos/vitna-code/releases) / `brew install convexityos/tap/vitna-code` |
| [`agent-mandate`](https://github.com/convexityos/agent-mandate) | Reference runtime (`@vitna/mandate` / `vitna-mandate`) for Agent Mandate Protocol v1 (`am/1`): fail-closed caveat-lattice and budget enforcement for Google AP2, OpenAI/Stripe ACP, Stripe/Tempo MPP, and HTTP 402/x402. | `npm i @vitna/mandate` / `pip install vitna-mandate` |
| [`stack-guard`](https://github.com/convexityos/stack-guard) | Zero-dependency GitHub Action (`convexityos/stack-guard@v1`) that fails CI on upcoming AI model retirements and standing-decision drift (keyless `vitna.stack.json` or live org mode). | `uses: convexityos/stack-guard@v1` |
| [`vitna-vec`](https://github.com/convexityos/vitna-vec) | Compact 7-file Apache-2.0 Rust mmap binary-quantized IVF + `int8`/`sq4` rescore vector search engine with SHA-256 manifest verification and S3/R2 range-read paging. | [Releases](https://github.com/convexityos/vitna-vec/releases) / `brew install convexityos/tap/vitna-vec` |
| [`vitna-sdk`](https://github.com/convexityos/vitna-sdk) | Zero-dependency JS/TS & Python SDKs (`vitna-web`) and MCP server manifest for Vitna Web, Search, Unblocker, and keyless signed Witness AI intelligence. | `npm i vitna-web` / `pip install vitna-web` |
| [`homebrew-tap`](https://github.com/convexityos/homebrew-tap) | Homebrew formulae for ConvexityOS and Vitna CLI binaries. | `brew tap convexityos/tap` |

## Convexity: Financial Intelligence and Provenance

| Repository | What it does | Install / Release |
|---|---|---|
| [`sec-redline`](https://github.com/convexityos/sec-redline) | Deterministic, zero-LLM, zero-dependency Python library and CLI for SEC 10-K/10-Q section isolation (Part I/II aware, TOC-safe, footer-stripped), sentence-level redlining, and keyword-delta scoring. | `pip install sec-redline` |
| [`convexity-api`](https://github.com/convexityos/convexity-api) | Public OpenAPI contract, MCP server manifest, zero-dependency Python & TypeScript SDKs, Excel/Google Sheets formulas (`=CVX.*`), offline `optera.provenance.v1` receipt verifier (`verify-receipt`), and an 8-case financial agent freshness & provenance eval suite. | [Releases](https://github.com/convexityos/convexity-api/releases) |

## Quick Install

```bash
# Homebrew tap (macOS and Linux)
brew tap convexityos/tap
brew install convexityos/tap/vitna-local
brew install convexityos/tap/vitna-runtime-rs
brew install convexityos/tap/vitna-anchor
brew install convexityos/tap/vitna-code
brew install convexityos/tap/vitna-vec

# Agent Mandate runtime (AP2, ACP, MPP, HTTP 402/x402)
npm install @vitna/mandate
pip install vitna-mandate

# Vitna SDKs & local wrapper
npm install vitna-web
pip install vitna-web vitna-local

# Deterministic SEC 10-K/10-Q redliner (pure Python stdlib)
pip install sec-redline

# Zero-install Vitna Local MCP server via npx
npx -y vitna-local mcp
```

## Links

- Convexity: [convexityos.com](https://convexityos.com) ([Docs](https://convexityos.com/developers) / [MCP](https://convexityos.com/mcp))
- Vitna: [vitna.ai](https://vitna.ai) ([Docs](https://vitna.ai/docs) / [Anchor](https://vitna.ai/anchor) / [Local](https://vitna.ai/local))
- X: [@convexityos](https://x.com/convexityos)
- Contact: hello@convexityos.com
