# Changelog

## [v0.1.2](https://github.com/runapi-ai/qwen/releases/tag/v0.1.2) - 2026-12-22

### Added
- Add Qwen4-Max text model discovery with Chat Completions and basic text compatibility protocols.


## [v0.1.1](https://github.com/runapi-ai/qwen/releases/tag/v0.1.1) - 2026-10-15

### Added
- Document Qwen3.6-27B, Qwen3.6-35B-A3B, Qwen3.5-397B-A17B, Qwen3.5-122B-A10B, Qwen3.5-27B, Qwen3.5-35B-A3B, Qwen3-Coder-Next, Qwen3-VL-235B-A22B-Thinking and Qwen3-VL-235B-A22B-Instruct through Chat Completions, with OpenAI Responses, Anthropic Messages and Gemini contents for text requests, and image input on Chat Completions for every listed model except Qwen3-Coder-Next.

### Removed
- Drop qwen3-next-80b-a3b-instruct, which RunAPI no longer serves.
  Migration: Use qwen3-coder-next for coding work or qwen3.6-35b-a3b for general text requests.
